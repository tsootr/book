# 20. Project: a link shortener

The chapters so far taught one idea at a time. This one builds a whole program, the way you would at work: a **link shortener**, a web service that turns a long address into a short one. `https://sho.rt/docs` sends your browser on to `https://example.com/a/very/long/path`, and the service counts how many times each short link was followed.

The service is small enough to read in one sitting. It still has everything a production service needs: a database with migrations, input checks, typed errors that become JSON error responses, an API key, configuration, logs, tests for each layer and a container image. By the end you will know how to lay out a service, which part of the code each concern belongs in, and how to test it without a network or a database server.

<!-- project: examples/projects/shorty -->

> The complete project is in [examples/projects/shorty](https://github.com/tsootr/examples/tree/main/projects/shorty). Each code block below is a part of one of its files, named above the block; `tsootr test --docs` checks that the blocks still match the files.

What you need: chapters 1 to 14. The project uses [capabilities](12-capabilities.md) for the database, [errors](08-errors.md) for every failure, and the [web modules](14-building-a-web-service.md) for HTTP, SQL and configuration.

## What you will build

| Request | What it does |
|---|---|
| `GET /{code}` | sends the browser to the link's address, and counts the visit |
| `POST /api/links` | creates a link: `{"url": "https://…", "code": "docs"}`; without `code`, a random one is chosen |
| `GET /api/links/{code}` | the link, with its visit count |
| `DELETE /api/links/{code}` | deletes the link |
| `GET /health` | answers `ok`, for the load balancer |

Requests under `/api` need an API key. Following a link doesn't.

A session with the finished service, using the command-line HTTP client `curl`:

```console
$ curl -s -X POST localhost:8080/api/links \
    -H "Authorization: Bearer $SHORTY_API_KEY" \
    -d '{"url": "https://example.com/a/very/long/path", "code": "docs"}'
{"code":"docs","url":"https://example.com/a/very/long/path","short_url":"http://localhost:8080/docs","visits":0,"created_at":"2026-03-01T09:30:00Z"}

$ curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" localhost:8080/docs
302 https://example.com/a/very/long/path

$ curl -s localhost:8080/nope
{"type":"about:blank","status":404,"title":"no link with code nope","code":"not_found"}
```

## Creating the project

```console
$ tsootr new shorty --service
$ cd shorty
```

`--service` (*planned*) creates a web service skeleton: a `main` that starts an HTTP server, a `Dockerfile`, and an `AGENTS.md` file with instructions for AI assistants ([17](17-tooling-and-ai.md)). After this chapter, the project looks like this:

```text
shorty/
├── tsootr.toml
├── shorty.toml                 settings for running it on your machine
├── Dockerfile
├── AGENTS.md
├── migrations/
│   └── 0001_create_links.sql   the database schema
└── src/
    ├── main.tsr                configuration and startup        (module ~)
    ├── links/                  links: rules and storage          (module ~/links)
    │   ├── link.tsr
    │   ├── store.tsr
    │   ├── create.tsr
    │   └── links_test.tsr
    └── web/                    the HTTP API                      (module ~/web)
        ├── routes.tsr
        └── routes_test.tsr
```

The split follows one rule: **`~/links` knows nothing about HTTP, and `~/web` knows nothing about SQL.** `~/links` holds what a link is, which links are valid and how they are stored. `~/web` turns requests into calls to `~/links` and results into responses. Each module can then be read, changed and tested on its own. A directory is a module, and the files of a directory share their names without importing each other ([10](10-modules-and-packages.md#modules)).

## The data

A link is stored in one table. Migrations are SQL files applied in order, and each is applied once ([sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md#migrations)):

```sql file=migrations/0001_create_links.sql
CREATE TABLE links (
    code       TEXT PRIMARY KEY,
    url        TEXT NOT NULL,
    created_at TEXT NOT NULL,
    visits     INTEGER NOT NULL DEFAULT 0
);
```

The project uses SQLite, a database kept in one file, which needs no server. `created_at` is `TEXT` because SQLite stores times as text; the driver converts between that text and `Time` ([sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md)).

The same table as a Tsootr type:

```tsootr file=src/links/link.tsr
/// A short link: `GET /{code}` redirects to `url`.
@derive(Data, Row, Eq, Debug)
export(package) struct Link {
    code: Str,
    url: Str,
    created_at: Time,
    visits: Int,
}

/// The body of `POST /api/links`. Without a `code`, one is chosen at random.
@derive(Data, Debug)
export(package) struct NewLink {
    url: Str,
    code: Option<Str> = none,
}
```

`Row` reads a `Link` from a result row, by column name. `Data` converts it to and from JSON ([json](https://github.com/tsootr/lang/blob/main/docs/std/json.md)). `NewLink` is what a client sends: its `code` is optional, and a body without one decodes with `none`.

Then every way a request about links can fail, as one error type:

```tsootr file=src/links/link.tsr
/// Everything that can go wrong with a link. `Problem` turns each variant
/// into a JSON error response with its status.
@derive(Error, Problem, Debug)
export(package) enum LinkError {
    @{ status: 404, msg: "no link with code {code}" }
    NotFound(code: Str),

    @{ status: 409, msg: "the code {code} is already taken" }
    Taken(code: Str),

    @{ status: 422, msg: "{reason}" }
    Invalid(reason: Str),

    @{ status: 503, msg: "no free code found; try again" }
    NoFreeCode,

    @{ status: 500, msg: "database error", source: cause }
    Db(cause: sql.Error),
}
```

Writing the errors first is a good habit: the list is the service's contract for failures, and each variant carries its HTTP status, so no handler maps errors to statuses by hand ([08](08-errors.md#http-responses-deriveproblem)). `source: cause` lets `try` turn an `sql.Error` into `LinkError.Db` by itself ([08](08-errors.md#error-conversion)). A client never sees the database error's text: for `5xx` errors, `Problem` sends only the message and logs the details.

## Checking input

Input from clients is checked before anything is stored. Two functions in `link.tsr` do it:

```tsootr file=src/links/link.tsr
/// Paths of the service that a code must not hide.
val RESERVED = ["api", "health"];

/// Only absolute `http` and `https` links can be shortened.
export(package) fn check_url(url: Str) -> () fails LinkError {
    guard url.len() <= 2048 else { fail .Invalid(reason: "a link has at most 2048 characters"); }
    val parsed = Url.parse(url) catch { _ => fail .Invalid(reason: "not a valid URL") };
    guard parsed.scheme() == "http" || parsed.scheme() == "https" else {
        fail .Invalid(reason: "only http and https links can be shortened");
    }
}

/// A code chosen by the client: 4 to 32 letters, digits, `-` or `_`.
export(package) fn check_code(code: Str) -> () fails LinkError {
    guard code.len() >= 4 && code.len() <= 32 else {
        fail .Invalid(reason: "a code has 4 to 32 characters");
    }
    guard code.chars().all(fn(c) => (c.is_ascii() && c.is_alphanumeric()) || c == '-' || c == '_') else {
        fail .Invalid(reason: "a code may only contain letters, digits, - and _");
    }
    guard !(code in RESERVED) else { fail .Invalid(reason: "{code} is reserved"); }
}
```

- **Why only `http` and `https`.** A short link hides where it leads. A `javascript:` address would run code in the browser of whoever clicks it, so the service refuses every other kind of address. `Url.parse` accepts relative addresses such as `/docs` too; their scheme is empty, so they are refused as well ([encoding](https://github.com/tsootr/lang/blob/main/docs/std/encoding.md)).
- **Why reserved codes.** The routes `/health` and `/api/…` are more specific than `/{code}`, so they win ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#router)). A link with the code `health` could never be followed.
- `guard … else` states the condition that must hold and leaves the function when it doesn't ([03](03-control-flow.md)), so each rule is one statement.

## Storing links

The code that creates links shouldn't depend on which database holds them. It asks for a **capability** instead ([12](12-capabilities.md#user-defined-capabilities-dependency-injection)):

```tsootr file=src/links/store.tsr
/// Where links are kept. Code that reads or writes links asks for this
/// capability; `main` provides `SqlLinks`, and tests can provide another.
export(package) capability trait LinkStore {
    fn insert(self, code: Str, url: Str, at: Time) -> Link fails LinkError;
    fn get(self, code: Str) -> Link fails LinkError;
    /// Counts one visit and returns the link's URL.
    fn visit(self, code: Str) -> Str fails LinkError;
    fn delete(self, code: Str) -> () fails LinkError;
}
```

A function that uses links says `with LinkStore` in its signature, and calls `LinkStore.get(code)`. Whoever calls it decides which implementation is used, with `using LinkStore = … { }`.

The implementation on SQL:

```tsootr file=src/links/store.tsr
/// The links in an SQL database.
export(package) struct SqlLinks { db: Db }

impl SqlLinks {
    /// Applies the pending migrations, then uses the database.
    fn open(own db: Db) -> SqlLinks fails sql.Error, FsError with Fs, Log {
        for name in try sql.migrate(db, sql.embedded_migrations()) {
            log.info("migration applied", ["name": name]);
        }
        SqlLinks { db }
    }
}

impl LinkStore for SqlLinks {
    fn insert(self, code: Str, url: Str, at: Time) -> Link fails LinkError {
        self.db.query_one<Link>(sql"""
            INSERT INTO links (code, url, created_at) VALUES ({code}, {url}, {at})
            RETURNING code, url, created_at, visits""") catch {
            .UniqueViolation(_) => fail .Taken(code: code),
            e => fail .Db(cause: e),
        }
    }
```

- **`SqlLinks.open` is the only way to get a `SqlLinks`.** It applies the migrations first, so no code can use a database whose schema is out of date. `sql.embedded_migrations()` puts the files of `migrations/` into the program when it is compiled, so the deployed program doesn't need the folder.
- **`own db`.** `open` keeps the `Db` in the struct it returns, so it takes ownership of it ([06](06-memory.md#parameter-conventions)).
- **Each `{value}` in `sql"…"` is a parameter, not text.** A code such as `x'; DROP TABLE links; --` is stored as it is, harmlessly ([sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md#queries-are-templates-never-strings)).
- **"Already taken" comes from the database.** The insert doesn't check first whether the code exists. Two requests could both check, both see nothing and both insert. The primary key makes the second insert fail with `UniqueViolation`, which `catch` turns into `Taken`.
- **`code` in the error.** `code` is borrowed from the caller, and the error keeps a copy, which a `Str` makes by itself ([06](06-memory.md#texts)).

Following a link must count the visit and read the address:

```tsootr file=src/links/store.tsr
    fn visit(self, code: Str) -> Str fails LinkError {
        // One statement counts the visit and reads the URL, so two visits at
        // the same time can't both read the old count.
        val url = try self.db.query_opt<Str>(
            sql"UPDATE links SET visits = visits + 1 WHERE code = {code} RETURNING url");
        url ?? fail .NotFound(code: code)
    }
```

The server handles each request in its own task, at the same time as others ([13](13-concurrency.md)). Reading the count, adding one and writing it back as separate steps would lose visits when two requests interleave. `visits = visits + 1` lets the database do the addition, and `RETURNING url` gives back the address from the same statement.

## Choosing codes

When the client gives no code, the service draws one:

```tsootr file=src/links/create.tsr
/// Letters and digits that can't be mistaken for one another:
/// no `0`, `O`, `1`, `l` or `I`.
val ALPHABET = "abcdefghijkmnpqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ23456789";

/// A random code of 7 characters. With 56 possible characters there are
/// 56⁷, about 1.7 million million, different codes.
export(package) fn random_code() -> Str with Rand {
    val chars: List<Char> = ALPHABET.chars().collect();
    mut code = "";
    for _ in 0..7 {
        code.push(chars[rand.int(0..chars.len())]);
    }
    code
}
```

Randomness is a capability too (`with Rand`): in tests, `SeededRand` gives the same codes on every run ([os](https://github.com/tsootr/lang/blob/main/docs/std/os.md#randomness-rand-capability-rand)).

Creating a link puts the pieces together:

```tsootr file=src/links/create.tsr
/// Checks `new` and stores it, under its own code or a random one.
export(package) fn create(new: NewLink) -> Link fails LinkError with LinkStore, Clock, Rand {
    try check_url(new.url);
    if new.code is some(code) {
        try check_code(code);
        return try LinkStore.insert(code, new.url, Time.now());
    }
    // A random code is almost never taken. When it is, draw another.
    for _ in 0..5 {
        val link = LinkStore.insert(random_code(), new.url, Time.now()) catch {
            .Taken(_) => continue,
            e => fail e,
        };
        return link;
    }
    fail .NoFreeCode
}
```

The signature tells the whole story: `create` reads and writes links, reads the clock, draws random numbers, and fails only with a `LinkError`. Nothing in it mentions SQL or HTTP.

A random code that is already taken is replaced by another; a code chosen by the client that is taken is an error, because the client asked for that exact code. Five attempts are far more than needed: with a million links stored, the chance that one random code is taken is about one in 1.7 million.

## Testing the links module

The tests use the real `SqlLinks` on an in-memory SQLite database, so the SQL is tested too:

```tsootr file=src/links/links_test.tsr
/// A store on an empty in-memory database, with the migrations applied.
/// The database keeps the `Fs` it was opened with, so callers don't need one.
fn memory_store() -> SqlLinks fails Error {
    using Fs = MemFs.new(), Log = CaptureLog.new() {
        try SqlLinks.open(try sqlite.open(":memory:"))
    }
}

test "a link keeps the code it was given" {
    using LinkStore = try memory_store(), Clock = FakeClock.at("2026-03-01T09:30:00Z"), Rand = SeededRand.new(1) {
        val link = try create(NewLink { url: "https://example.com/docs", code: some("docs") });
        expect_eq(link.code, "docs");
        expect_eq(link.visits, 0);
        expect_eq(try LinkStore.get("docs"), link);
    }
}
```

A test starts with no capabilities ([11](11-testing.md)), so it says exactly what the code under test may use. The clock and the random numbers are fakes, so every run is the same.

Retrying a taken code is the kind of path that is rarely tested, because it rarely happens. A fixed seed makes it happen on purpose:

```tsootr file=src/links/links_test.tsr
test "a random code that is taken is replaced by another" {
    // The same seed gives the same first code: take it before `create` does.
    mut first = "";
    using Rand = SeededRand.new(7) { first = random_code(); }
    using LinkStore = try memory_store(), Clock = FakeClock.at("2026-03-01T09:30:00Z"), Rand = SeededRand.new(7) {
        _ = try LinkStore.insert(first, "https://example.com/a", Time.now());
        val link = try create(NewLink { url: "https://example.com/b" });
        expect(link.code != first);
    }
}
```

The file has five more tests: a code used twice, visit counting, the shape of random codes, and the URL and code checks.

## The HTTP API

`~/web` maps requests to the functions of `~/links`:

```tsootr file=src/web/routes.tsr
export(package) fn routes(cfg: WebConfig) -> Router with LinkStore, Clock, Rand {
    Router.new()
        .get("/health", fn(_) => "ok")
        .get("/:code", follow)
        .group("/api", fn(r) => r
            .use(require_api_key(cfg.api_key))
            .post("/links", fn[base = cfg.public_url](req) => try create_link(req, base))
            .get("/links/:code", fn[base = cfg.public_url](req) => try link_info(req, base))
            .delete("/links/:code", delete_link))
        .use(http.middleware.request_id())
        .use(http.middleware.access_log())
}
```

- **The router takes its capabilities when it is created.** `routes` has `with LinkStore, Clock, Rand`, and each handler uses the implementations that were current when `routes` was called ([04](04-functions.md#closures)). `main` creates the router inside `using LinkStore = …`.
- **Capture lists.** Two handlers need the public address to build short URLs. They are stored in the router, so they can't borrow `cfg`: `fn[base = cfg.public_url](req) => …` gives each its own copy ([04](04-functions.md#capture-lists-optional)).
- **Middleware for the API only.** `group` applies `require_api_key` to the routes under `/api`, and nowhere else. `request_id` and `access_log` apply to every route.

The handlers are short, because the work is done in `~/links`:

```tsootr file=src/web/routes.tsr
/// `GET /{code}`: counts the visit and sends the browser on.
fn follow(req: Request) -> Response fails LinkError, BadRequest with LinkStore {
    val url = try LinkStore.visit(try req.param("code"));
    // 302, not 301: browsers keep a 301 and stop asking, so later visits wouldn't be counted.
    Response.redirect(url, status: Status.Found)
}

/// `POST /api/links`
fn create_link(req: Request, base: Str) -> Response fails LinkError, BadRequest with LinkStore, Clock, Rand {
    val link = try links.create(try req.json<NewLink>());
    Response.json(view(link, base), status: Status.Created)
}

/// `GET /api/links/{code}`
fn link_info(req: Request, base: Str) -> LinkView fails LinkError, BadRequest with LinkStore {
    view(try LinkStore.get(try req.param("code")), base)
}

/// `DELETE /api/links/{code}`: answers `204 No Content`.
fn delete_link(req: Request) -> () fails LinkError, BadRequest with LinkStore {
    try LinkStore.delete(try req.param("code"))
}
```

Each handler fails with `LinkError` or `BadRequest` (a body that isn't valid JSON, for instance). Both turn into problem responses, so a handler only returns its result. `link_info` returns a `LinkView`, which is sent as JSON, and `delete_link` returns `()`, which is sent as `204 No Content` ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#how-requests-are-handled)).

The API key check is a middleware, a function that runs before the handler and can answer instead of it:

```tsootr file=src/web/routes.tsr
/// Requests must carry `Authorization: Bearer <key>`.
fn require_api_key(own key: Str) -> Middleware {
    val expected = Bytes.from("Bearer {key}");
    fn(req: Request, next: Next) => {
        val given = Bytes.from(req.header("Authorization") ?? "");
        // Compares in constant time, so response times don't reveal how much of the key was right.
        guard crypto.equal(given, expected) else {
            return Response.problem(Status.Unauthorized, "missing or wrong API key");
        }
        next.run(req)
    }
}
```

`==` on text stops at the first difference, so it takes slightly longer when more of the key is right. Someone who measures many response times could find the key one character at a time. `crypto.equal` always takes the same time ([crypto](https://github.com/tsootr/lang/blob/main/docs/std/crypto.md)).

## Testing the API

`TestClient` sends requests to the router in memory: no port, no network ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#testing)). A helper creates the whole service on an empty database:

```tsootr file=src/web/routes_test.tsr
/// Runs `f` with a client for the whole service, on an empty in-memory database.
/// The router takes the capabilities of the `using` it is created in, so `f` needs none.
fn with_service(f: fn(TestClient) -> () fails Error) -> () fails Error {
    using Fs = MemFs.new(), Log = CaptureLog.new() {
        val store = try SqlLinks.open(try sqlite.open(":memory:"));
        using LinkStore = store, Clock = FakeClock.at("2026-03-01T09:30:00Z"), Rand = SeededRand.new(1) {
            try f(TestClient.new(routes(test_config())));
        }
    }
}

test "a short link redirects and counts visits" {
    try with_service(fn(app) => {
        val api = app.with_header("Authorization", "Bearer {KEY}");
        val created = api.post("/api/links", json: ["url": "https://example.com/a", "code": "demo"]);
        expect_eq(created.status, Status.Created);
        expect_eq(created.json()["short_url"].as_str(), some("https://sho.rt/demo"));

        val visit = app.get("/demo");
        expect_eq(visit.status, Status.Found);
        expect_eq(visit.headers.get("Location"), some("https://example.com/a"));
        _ = app.get("/demo");
        expect_eq(api.get("/api/links/demo").json()["visits"].as_int(), some(2));
    });
}
```

These tests check what a client sees: statuses, headers and JSON. The rules themselves were tested in `~/links`, so the API tests only need one case per kind of response. Three more tests in the file cover errors, the API key and deleting.

```console
$ tsootr test
  ✓ links: a link keeps the code it was given                     0.4 ms
  ✓ links: a code can only be used once                           0.3 ms
  ✓ links: visits are counted                                     0.3 ms
  ✓ links: random codes have 7 unambiguous characters             2.1 ms
  ✓ links: a random code that is taken is replaced by another     0.3 ms
  ✓ links: only http and https links are accepted                 0.1 ms
  ✓ links: codes are checked                                      0.1 ms
  ✓ web: a short link redirects and counts visits                 0.6 ms
  ✓ web: errors are problem responses                             0.7 ms
  ✓ web: the API needs the key, following links doesn't           0.4 ms
  ✓ web: deleting a link                                          0.5 ms
11 passed, 0 failed
```

## Configuration and startup

`main` reads the settings, opens the database and starts the server:

```tsootr file=src/main.tsr
/// Every setting of the service. Each comes from `shorty.toml`, an
/// environment variable or a flag, in increasing order of priority.
@derive(Config, Debug)
struct AppConfig {
    @config(env: "PORT", default: 8080)                 port: Int,
    @config(env: "SHORTY_DB", default: "shorty.db")     database: Path,
    @config(env: "SHORTY_PUBLIC_URL")                   public_url: Str,
    @config(env: "SHORTY_API_KEY", secret)              api_key: Str,
}

fn main() -> () fails Error {
    val cfg = try config.load_optional<AppConfig>(file: "shorty.toml");
    val store = try SqlLinks.open(try sqlite.open(cfg.database));
    using LinkStore = store {
        val server = try Server.bind(":{cfg.port}");
        log.info("listening", ["addr": server.local_addr(), "public_url": cfg.public_url]);
        try server.serve(web.routes(WebConfig { public_url: cfg.public_url, api_key: cfg.api_key }))
    }
}
```

- **Settings are checked before anything starts.** `public_url` and `api_key` have no default, so the program stops at once, naming the missing setting, if they aren't given ([config](https://github.com/tsootr/lang/blob/main/docs/std/config.md)).
- **The key never appears in logs.** `secret` hides it in `Debug` output and in log fields.
- **`Clock` and `Rand` aren't provided here.** `main` holds every standard capability, with the real implementations ([12](12-capabilities.md#standard-capabilities)). Only `LinkStore` is the program's own.

The settings for development go in `shorty.toml`, and the secret in an environment variable:

```toml file=shorty.toml
# Settings for running shorty on your own machine.
# Each one can be overridden by an environment variable (SHORTY_PUBLIC_URL, …) or a flag (--port 9000).
port = 8080
database = "shorty.db"
public_url = "http://localhost:8080"
# api_key is a secret: set SHORTY_API_KEY instead of writing it here.
```

```console
$ SHORTY_API_KEY=dev-key tsootr run
{"time":"2026-03-01T09:30:00.001Z","level":"info","msg":"migration applied","name":"0001_create_links.sql"}
{"time":"2026-03-01T09:30:00.002Z","level":"info","msg":"listening","addr":"0.0.0.0:8080","public_url":"http://localhost:8080"}
```

In a terminal the log lines are shown in a readable form; when the output goes to a file or another program they are JSON, one object per line ([log](https://github.com/tsootr/lang/blob/main/docs/std/log.md)). Each request adds a line from `access_log`:

```text
{"time":"2026-03-01T09:31:12.408Z","level":"info","msg":"request","method":"GET","path":"/docs","status":302,"duration_ms":0.4,"request_id":"01JNM8Q4"}
```

[Chapter 21](21-project-log-analyzer.md) builds a command-line tool that reads these lines.

## Building and deploying

A release build is in `target/release/shorty`. `--target` with other systems than Linux on x86-64 is *planned*.

```console
$ tsootr build --release --target linux-x64
$ ls -lh target/release/shorty
-rwxr-xr-x 1 you you 2.1M Mar  1 09:40 target/release/shorty
```

The result is one file that contains the whole program, including the migrations. The `Dockerfile` that `tsootr new --service` created copies it into an otherwise empty image:

```text file=Dockerfile
# Created by `tsootr new --service`. The program is one self-contained file,
# so the image holds nothing else.
FROM scratch
COPY target/release/shorty /shorty
ENV SHORTY_DB=/data/shorty.db
VOLUME /data
EXPOSE 8080
ENTRYPOINT ["/shorty"]
```

- **The database lives in `/data`**, a volume that outlives the container. Back it up like any other file.
- **Health checks** call `GET /health`.
- **Stopping is safe.** On `SIGTERM`, the server stops accepting connections and lets the requests in progress finish ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#how-requests-are-handled)).
- **One instance at a time.** An SQLite file belongs to one machine. To run several instances behind a load balancer, use PostgreSQL (below).

## Where to go next

Each of these is a small change, because each concern has one place:

- **PostgreSQL.** Replace `sqlite.open` with `postgres.connect` in `main`. The queries are standard SQL and work unchanged; the store's tests can run on a real server with `testing.postgres()` ([testing](https://github.com/tsootr/lang/blob/main/docs/std/testing.md#throwaway-services)).
- **Caching popular links.** Wrap `SqlLinks` in another `LinkStore` implementation that keeps recent links in Redis ([redis](https://github.com/tsootr/lang/blob/main/docs/std/redis.md)); nothing outside `main` changes.
- **Rate limiting** link creation with `http.middleware.rate_limit` ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#middleware)).
- **Admin commands** in the same program (`shorty links delete docs`), sharing the configuration and the store ([cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md#commands-and-configuration)).
- **A web page** with a form for creating links, using `html"…"` templates ([html](https://github.com/tsootr/lang/blob/main/docs/std/html.md)).

## Design rationale

- **One error type per module, with statuses on the variants.** The alternative, mapping errors to statuses in each handler, spreads one decision over many places and lets two handlers answer the same failure differently.
- **A capability for storage, not a global database handle.** The signature of `create` shows that it touches storage, tests choose the implementation with `using`, and swapping SQLite for PostgreSQL or adding a cache touches only `main`. Mock frameworks in other ecosystems reach the same goal by replacing code at run time; here it is ordinary typed code.
- **Tests against an in-memory SQLite database rather than fakes of the store.** A fake would test the code around the SQL but not the SQL. The in-memory database runs in microseconds, so there is little reason to fake it, and the API tests use it too.
- **SQLite to start.** A first version that needs no database server is easier to run, test and deploy. Code written against `Db` moves to PostgreSQL by changing one line.
