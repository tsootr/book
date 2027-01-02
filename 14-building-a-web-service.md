# 14. Building a web service

By now you know the language: values and borrows, errors, traits, modules, tests, capabilities and tasks. This chapter puts them together into what most Tsootr programs are: a web service. You will read a complete JSON API first, then meet each standard library module a production service uses (HTTP, JSON, SQL, caching, logging, configuration), and finish with a larger service that combines them.

The standard library's goal is that a production API needs **no third-party package**. This chapter is a guided tour; every module is documented in full, type by type, in the [standard library reference](https://github.com/tsootr/lang/blob/main/docs/std/README.md).

## A first service: a JSON API

Start with a whole program. It is a complete HTTP service with an in-memory store, validation, typed errors, shared state that is safe to use from many requests at once, and tests. Every feature in it was taught in an earlier chapter; the notes after it say where. The rest of this chapter then goes through each standard library module a service uses.

```tsootr no_run
import std/net/http;
import std/net/http.{Server, Request, Response, Status};
import std/json;
import std/sync.{Mutex};

/// A todo item, serialisable to/from JSON.
@derive(Data, Eq, Debug, Copy)
struct Todo {
    id: Int,
    title: Str,
    done: Bool = false,          // default field value
}

@derive(Data)
struct NewTodo {
    title: Str,
}

/// Errors are data. The `@{ … }` line above each case gives its message and HTTP status,
/// and `Problem` turns each case into a JSON error response.
@derive(Error, Problem, Debug)
variant ApiError {
    @{ status: 404, msg: "todo {id} not found" }
    NotFound(id: Int),

    @{ status: 422, msg: "{reason}" }
    Invalid(reason: Str),
}

/// The application state. `Mutex` makes it safe to share between request tasks.
struct Store {
    next_id: Int = 1,
    items: Map<Int, Todo> = [:],
}

impl Store {
    fn add(mut self, title: Str) -> Todo fails ApiError {
        if title.trim().is_empty() {
            fail .Invalid(reason: "title must not be empty");
        }
        val todo = Todo { id: self.next_id, title };
        self.items[todo.id] = todo.copy();   // explicit copy: the map keeps one, we return one
        self.next_id += 1;
        todo                                 // last use: moved out, no copy
    }

    fn get(self, id: Int) -> Todo fails ApiError {
        self.items[id]?.copy() ?? fail .NotFound(id: id)   // a map lookup returns an Option
    }
}

fn routes(store: SyncSharedPtr<Mutex<Store>>) -> http.Router {
    http.Router.new()
        .get("/todos/:id", fn(req) => {
            val id = try req.param_int("id");                // 400 if not an integer
            val todo = try store.lock(fn(mut s) => try s.get(id));        // 404 problem response
            Response.json(todo)
        })
        .post("/todos", fn(req) => {
            val body = try req.json<NewTodo>();
            val todo = try store.lock(fn(mut s) => try s.add(body.title));
            Response.json(todo, status: Status.Created)
        })
}

fn main() -> () fails Error {
    val store = SyncSharedPtr.new(Mutex.new(Store {}));
    val server = try Server.bind("0.0.0.0:8080");
    log.info("listening on {server.local_addr()}");
    try server.serve(routes(store))       // each request runs in its own task
}

// ---------------------------------------------------------------- tests

test "adding a todo assigns increasing ids" {
    mut store = Store {};
    val a = try store.add("write spec");
    val b = try store.add("write compiler");
    expect(a.id == 1);
    expect(b.id == 2)
}

test "empty titles are rejected" {
    mut store = Store {};
    expect_err(store.add("   "), ApiError.Invalid(reason: "title must not be empty"))
}

test "GET unknown todo returns 404" {
    val app = http.TestClient.new(routes(SyncSharedPtr.new(Mutex.new(Store {}))));
    val res = app.get("/todos/42");
    expect(res.status == Status.NotFound);
    expect(res.json()["title"].as_str() == some("todo 42 not found"))
}
```

```
$ tsootr test
  ✓ adding a todo assigns increasing ids        0.1 ms
  ✓ empty titles are rejected                   0.0 ms
  ✓ GET unknown todo returns 404                0.4 ms
3 passed, 0 failed
```

What to notice, and where each part was taught:

- **No pointers and no lifetimes.** `Store.add` takes `mut self`, which gives it exclusive, temporary mutable access. `get` takes `self`, a read-only borrow ([06](06-memory.md#parameter-conventions)).
- **Moves are implicit, copies are explicit.** Returning `todo` on its last use moves it. Putting it in the map *and* returning it requires `.copy()`, so the cost is visible ([06](06-memory.md#moves-implicit-on-last-use)).
- **Errors are declared, and they are data.** `-> Todo fails ApiError` returns a `Todo` or fails with an `ApiError`. `fail` returns an error, and `try` propagates one up to the router, where `@derive(Problem)` turns it into a JSON response with the right status (`404`, `422`) without any mapping code in the handlers ([08](08-errors.md)).
- **Absence is explicit.** `self.items[id]` returns an `Option<Todo>`, and the code must say what happens when it is missing (`?? fail .NotFound(…)`). There is no unwrap to crash the server ([08](08-errors.md#optionals-optiont)).
- **Concurrency without ceremony.** The HTTP server runs every request in its own lightweight task. Shared state must be wrapped in `SyncSharedPtr<Mutex<...>>`, otherwise the program would not compile ([13](13-concurrency.md)).
- **Tests are part of the file.** `http.TestClient` runs the router in memory, with no sockets ([11](11-testing.md)).

## The modules of a service

| Module | Contents |
|---|---|
| [`std/net/http`](https://github.com/tsootr/lang/blob/main/docs/std/http.md) | HTTP/1.1, HTTP/2 (and HTTP/3 behind a feature flag) server and client, router, middleware, Server-Sent Events, WebSockets, `TestClient` |
| [`std/json`](https://github.com/tsootr/lang/blob/main/docs/std/json.md) | `@derive(Data)` encode/decode, streaming, JSON5, `Json` dynamic value |
| [`std/toml`](https://github.com/tsootr/lang/blob/main/docs/std/toml.md), [`std/yaml`](https://github.com/tsootr/lang/blob/main/docs/std/yaml.md), [`std/xml`](https://github.com/tsootr/lang/blob/main/docs/std/xml.md) | other data formats; TOML and YAML use the same `Data` derive |
| [`std/sql`](https://github.com/tsootr/lang/blob/main/docs/std/sql.md) | database-agnostic interface, connection pool, migrations. Drivers: `std/sql/postgres`, `std/sql/mysql`, `std/sql/mariadb`, `std/sql/sqlite` |
| [`std/redis`](https://github.com/tsootr/lang/blob/main/docs/std/redis.md) | Redis, Valkey and compatible servers: caching, shared rate limits, queues, pub/sub, locks |
| [`std/log`](https://github.com/tsootr/lang/blob/main/docs/std/log.md) | structured logging with pluggable sinks, formatters and processors, tracing spans, OpenTelemetry export |
| [`std/metrics`](https://github.com/tsootr/lang/blob/main/docs/std/metrics.md) | counters, gauges, histograms, Prometheus endpoint |
| [`std/config`](https://github.com/tsootr/lang/blob/main/docs/std/config.md) | typed configuration from env, files (TOML, YAML, JSON, JSON5) and flags |
| [`std/time`](https://github.com/tsootr/lang/blob/main/docs/std/time.md) | `Time`, `Instant`, `Duration`, time zones, formatting |
| [`std/crypto`](https://github.com/tsootr/lang/blob/main/docs/std/crypto.md) | hashing, HMAC, AEAD, password hashing (argon2id), JWT, random tokens |
| [`std/net/tls`](https://github.com/tsootr/lang/blob/main/docs/std/tls.md) | TLS 1.2 and 1.3 client and server, written in Tsootr |
| [`std/io`](https://github.com/tsootr/lang/blob/main/docs/std/io.md), [`std/fs`](https://github.com/tsootr/lang/blob/main/docs/std/fs.md), [`std/net`](https://github.com/tsootr/lang/blob/main/docs/std/net.md) | streams, files, sockets |
| [`std/net/tcp`](https://github.com/tsootr/lang/blob/main/docs/std/tcp.md), [`std/net/udp`](https://github.com/tsootr/lang/blob/main/docs/std/udp.md), [`std/net/ip`](https://github.com/tsootr/lang/blob/main/docs/std/ip.md), [`std/net/dns`](https://github.com/tsootr/lang/blob/main/docs/std/dns.md) | connections, datagrams, addresses, and names with their DNS entries |
| [`std/sync`](https://github.com/tsootr/lang/blob/main/docs/std/sync.md) | `Mutex`, `RwLock`, `Atomic`, `Semaphore`, `Once`, `WorkQueue` |
| [`std/image`](https://github.com/tsootr/lang/blob/main/docs/std/image.md) | upload checks, thumbnails, rotation, metadata removal, JPEG/PNG/WebP/AVIF |
| [`std/compress`](https://github.com/tsootr/lang/blob/main/docs/std/compress.md), [`std/archive`](https://github.com/tsootr/lang/blob/main/docs/std/archive.md) | gzip, zstd, brotli; tar and zip archives with safe extraction |
| [`std/wire`](https://github.com/tsootr/lang/blob/main/docs/std/wire.md) | binary messages between services and in logs, Protocol Buffers |
| [`std/encoding`](https://github.com/tsootr/lang/blob/main/docs/std/encoding.md) | bytes as text: base64, hex, PEM |
| [`std/net/url`](https://github.com/tsootr/lang/blob/main/docs/std/url.md) | `Url`, `url"…"` |
| [`std/math`](https://github.com/tsootr/lang/blob/main/docs/std/math.md) | `Decimal` for money (exact, with rounding modes), `BigInt`, number functions, statistics |
| [`std/gpu`](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md), [`std/gpu/ops`](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md) | GPU kernels on every vendor and the operations of LLM inference ([19](19-gpu-programming.md)) |
| [`std/simd`](https://github.com/tsootr/lang/blob/main/docs/std/simd.md) | vector instructions for libraries that process bytes and numbers in bulk ([18](18-writing-libraries.md)) |
| [`std/testing`](https://github.com/tsootr/lang/blob/main/docs/std/testing.md) | fakes, throwaway databases (`testing.postgres()`, `testing.mysql()`, …), snapshot helpers |

## HTTP server

Full API: [std/net/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md).

```tsootr fragment
import std/net/http.{Server, Router, Request, Response, Status};

fn routes() -> Router with UserRepo {
    Router.new()
        .get("/health", fn(_) => Response.text(Status.Ok, "ok"))
        .get("/users/:id", get_user)
        .post("/users", create_user)
        .group("/admin", fn(r) => r.use(require_admin).get("/stats", stats))
        .use(http.middleware.request_id())
        .use(http.middleware.access_log())
        .use(http.middleware.timeout(10s))
}

fn get_user(req: Request) -> Response fails ApiError with UserRepo {
    val id = UserId(try req.param_int("id"));
    val user = try UserRepo.find(id) ?? fail .NotFound;
    Response.json(user)
}
```

- Each request runs in its own task, inside a scope that carries the request deadline and is cancelled if the client disconnects ([13](13-concurrency.md)).
- A handler is any function `fn(Request) -> R fails E with C` where `R: IntoResponse` and `E: IntoResponse`. `Response` and JSON-derivable values qualify as `R`. That is how `ApiError` turns into a status code.
- Middleware is a function `fn(Request, Next) -> Response`.
- A panic inside a handler yields a `500` response and an error log entry with a backtrace. The server keeps running.
- Graceful shutdown on SIGTERM drains in-flight requests.

```tsootr
@derive(Error, Problem, Debug)
variant ApiError {
    @{ status: 404, msg: "not found" }
    NotFound,

    @{ status: 400, msg: "invalid input: {reason}" }
    Invalid(reason: Str),

    @{ status: 500, msg: "internal error", source: cause }
    Internal(cause: Error),
}
```

`@derive(Problem)` turns each case into an RFC 9457 `application/problem+json` response with its `status`, a stable `code` and the data fields (except those listed in `private`). `5xx` errors expose only a generic title and a request id, while the full error is logged. See [designing error types](08-errors.md#designing-error-types) for the complete pattern, including validation errors. To control the response completely, implement `IntoResponse` by hand:

```tsootr fragment
impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        match self {
            NotFound        => Response.problem(Status.NotFound, "not found"),
            Invalid(reason) => Response.problem(Status.BadRequest, reason),
            Internal(e)     => {
                log.error("internal error", ["error": e]);
                Response.problem(Status.InternalServerError, "internal error")
            }
        }
    }
}
```

### Typed extraction

Handlers can declare typed inputs instead of parsing requests by hand. The router generates the extraction at compile time:

```tsootr fragment
@derive(Query)
struct ListParams {
    page: Int = 1,
    @validate(range: 1..=100) per_page: Int = 20,
    q: Option<Str>,
}

fn list_users(params: Query<ListParams>, auth: Auth) -> Page<User> fails ApiError with UserRepo { ... }
```

A query string that fails to parse or validate automatically produces a `400` problem response that names the failing fields.

## HTTP client

Full API: [std/net/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#http-client).

```tsootr no_run
# import std/net/http;
# @derive(Data) struct Repo { name: Str, stargazers_count: Int }
fn fetch_repo(owner: Str, name: Str) -> Repo fails http.Error with Net, Clock {
    val res = try http.Client.default()
        .get("https://api.github.com/repos/{owner}/{name}")
        .header("Accept", "application/json")
        .timeout(5s)
        .send();
    try res.error_for_status();
    try res.json<Repo>()
}
```

Connection pooling, HTTP/2, retries with backoff (`.retry(3)`) and redirect policies are built in. Every call needs `Net`, and `Clock` for its deadline, so tests use `FakeNet` ([11](11-testing.md#fakes-through-capabilities)).

## JSON

Full API: [std/json](https://github.com/tsootr/lang/blob/main/docs/std/json.md).

```tsootr
# import std/json;
# import std/json.{Json};
# @derive(Data, Debug) struct OrderId(Int);
# @derive(Data, Debug) struct Item { sku: Str, qty: Int }
@derive(Data, Debug)
struct Order {
    id: OrderId,
    @data(rename: "customerId") customer_id: Int,
    items: List<Item>,
    note: Option<Str>,               // missing or null → none
    @data(skip) internal: Int = 0,
}

val order = Order { id: OrderId(7), customer_id: 42, items: [Item { sku: "A1", qty: 3 }], note: none };
val text = json.encode(order);                       // Str
val pretty = json.encode(order, pretty: true);
val decoded = try json.decode<Order>(text);          // fails with json.DecodeError (with a path, e.g. "items[2].qty")
val any: Json = try json.parse(text);                // dynamic value
val qty = any["items"][0]["qty"].as_int();           // Option<Int>
println(text);
println(qty);
// Output:
// {"id":7,"customerId":42,"items":[{"sku":"A1","qty":3}],"note":null}
// some(3)
```

Indexing a dynamic `Json` value never panics: a missing key or index yields `Json.Null`, so a path can be chained and checked once at the end with `as_int()`, `as_str()`, … which return an `Option`.

Encoding and decoding code is generated at compile time: no reflection at runtime and no intermediate allocations. Variants whose cases carry no data encode as the case name (`"Pro"`). Other variants encode as tagged objects by default (`{"type": "Card", "last4": "4242"}`), configurable with `@data(tag: "kind")` or `@data(untagged)`.

`@derive(Data)` is not specific to JSON: the same type reads and writes [TOML](https://github.com/tsootr/lang/blob/main/docs/std/toml.md) and [YAML](https://github.com/tsootr/lang/blob/main/docs/std/yaml.md) with `toml.decode` and `yaml.decode`, and `json.decode(text, dialect: .Json5)` reads hand-written JSON5 ([std/json](https://github.com/tsootr/lang/blob/main/docs/std/json.md#json5)).

## HTML pages

Full API: [std/html](https://github.com/tsootr/lang/blob/main/docs/std/html.md). Complete example: [page.tsr](https://github.com/tsootr/examples/blob/main/templates/page.tsr).

Pages are written as `html"…"` template literals. A template is an ordinary expression of type `Html`, a page is a function, and a component is a function called with tag syntax:

```tsootr fragment
import std/net/url;
import std/html;
import std/html.{Html};

fn order_page(order: Order) -> Html => layout("Order {order.id}", html"""
    <h1>Order #{order.id}</h1>
    <table>
      <tr :for={line in order.lines}>
        <td>{line.product}</td>
        <td>{line.quantity}</td>
      </tr>
    </table>
    <p :if={order.paid}>Paid, thank you.</p>
    <p :else><a href={url"/orders/{order.id}/pay"}>Pay now</a></p>
    <.help_box topic="orders" />
    """);

fn show_order(req: Request) -> Response fails ApiError with Orders {
    val order = Orders.find(try req.param_int("id")) ?? fail .NotFound;
    Response.html(order_page(order))
}
```

- **Checked at compile time.** The compiler parses the markup: an unclosed or misspelled tag, a duplicate attribute, or a component called with a missing or mistyped attribute is a compile error pointing into the template.
- **Escaped by position.** `{value}` is escaped for where it appears: text, attribute or URL. URL attributes only accept `Url` values (from `url"…"`), so `javascript:` links can't be produced, and interpolation inside `<script>` is refused. `Html.raw(s)` is the only way around escaping, and the lint `raw-html` reports it.
- **Two attributes for logic.** `:for={x in xs}` repeats an element, `:if={cond}` keeps it conditionally, `:else` gives the alternative. Everything else is ordinary Tsootr: `match`, `??`, function calls.
- **Components are functions.** `<.help_box topic="orders" />` calls `fn help_box(topic: Str) -> Html`. The content between tags is the `children` parameter, and `<:name>…</:name>` passes a named slot. Layouts are components too.
- **Pure.** Building `Html` needs no capability, so templates can't do I/O and are tested by calling them: `page.select("tr")` queries the result with CSS selectors, and `expect_snapshot(page)` compares it with a stored copy.

`xml"…"` works the same way for XML documents such as feeds and sitemaps ([std/xml](https://github.com/tsootr/lang/blob/main/docs/std/xml.md)). For plain text, such as emails, a `"""…"""` string is enough.

## Real-time: Server-Sent Events and WebSockets

Full API: [std/net/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#server-sent-events). Complete example: [chat.tsr](https://github.com/tsootr/examples/blob/main/realtime/chat.tsr).

Both are part of `std/net/http`: they start as ordinary requests, go through the same router and middleware, and run in the request's task. A long-lived connection is simply a handler that keeps running. When the client disconnects, its task is cancelled; on shutdown, connections are closed cleanly.

**Server-Sent Events** push events from the server to the browser over a normal HTTP response. Use them for live updates: dashboards, notifications, job progress. The browser reconnects by itself and says where it left off.

```tsootr fragment
fn job_progress(req: Request) -> Response fails ApiError with Jobs {
    val job = Jobs.find(try req.param_int("id")) ?? fail .NotFound;
    Response.sse(fn(mut stream) {
        for step in job.progress() {
            try stream.send(Event.json(step).name("progress"));
        }
    })
}
```

**WebSockets** carry messages both ways. Use them when the client also sends a steady flow of messages: chat, collaborative editing, games. Reading and writing at the same time is two tasks in a `scope`:

```tsootr fragment
fn routes() -> Router with Rooms => Router.new().ws("/rooms/:id", chat);

fn chat(req: Request, ws: WebSocket) -> () fails WsError, RoomError with Rooms {
    val room = try Rooms.join(try req.param("id"));
    val (rx, tx) = ws.split();
    scope {
        spawn {                                         // room → this client
            for msg in room.messages() { try tx.send_json(msg); }
        }
        for msg in rx {                                 // this client → room
            try room.post(try msg.json<ChatMessage>());
        }
    }
}
```

When the client disconnects, the `for msg in rx` loop ends, the scope finishes and the sending task is cancelled.

Prefer Server-Sent Events when data only flows to the client: they are simpler on both sides and work through every proxy. Both are tested in memory with `TestClient.sse(path)` and `TestClient.ws(path)`.

## SQL

Full API: [std/sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md).

```tsootr no_run
# import std/sql;
import std/sql.{Db};
import std/sql/postgres;

@derive(Row)
struct User { id: Int, email: Str, name: Str }

fn find_by_email(db: Db, email: Str) -> Option<User> fails sql.Error with Net {
    try db.query_opt<User>(sql"SELECT id, email, name FROM users WHERE email = {email}")
}
```

- `sql"..."` is a **SQL template literal**: each interpolation becomes a bound parameter, never string concatenation, so SQL injection is impossible by construction. Passing a plain `Str` where a `SqlTemplate` is expected is a compile error.
- `@derive(Row)` maps columns to fields, and mismatches produce clear errors.
- *Planned:* with `tsootr build --check-sql` (backed by a configured dev database or a schema file), the compiler checks queries against the schema: column names, parameter types and result types.
- Transactions are RAII values: `tx = try db.begin()`. If `tx` is dropped without `commit()`, it rolls back.
- `tsootr db migrate` (*planned*) runs versioned migrations from `migrations/`.

The same template-literal mechanism protects other injection-prone formats: `html"..."` (HTML-aware escaping, see [HTML pages](#html-pages)), `shell"..."` (argv building, no shell), `url"..."` (percent-encoding). Libraries can add their own formats ([15](15-metaprogramming.md#template-literals)).

## Caching with Redis

Full API: [std/redis](https://github.com/tsootr/lang/blob/main/docs/std/redis.md). Complete example: [cache.tsr](https://github.com/tsootr/examples/blob/main/redis/cache.tsr).

`std/redis` works with Redis and every server that speaks its protocol, including Valkey and the managed cloud services. The most common use, caching a database read, is one call:

```tsootr fragment
fn show_product(req: Request, r: Redis, db: Db) -> Response fails ApiError {
    val id = try req.param_int("id");
    val product = try r.cached<Product>("product:{id}", ttl: 10m,
        fn() => try db.query_one<Product>(sql"SELECT * FROM products WHERE id = {id}"));
    Response.json(product)
}
```

- `cached` reads the key, or computes the value, stores it with the TTL and returns it. Concurrent misses compute it once, and if Redis is down the value is computed anyway, so the cache can't take the service down.
- Passed to `http.middleware.rate_limit(…, store: redis.RateLimiter.new(r))`, a rate limit is shared by every instance of the service.
- Streams with consumer groups make a durable job queue, pub/sub notifies other instances (for example to drop a local cache entry), and `r.lock(name, ttl)` returns a lock released when it goes out of scope.
- Tests use `Redis.in_memory()`, whose keys expire with the `Clock` capability, so `FakeClock` controls TTLs.

## Logging and tracing

Full API: [std/log](https://github.com/tsootr/lang/blob/main/docs/std/log.md).

```tsootr fragment
log.info("order placed", ["order_id": order.id, "total": order.total]);

fn checkout(cart: Cart) -> Order fails CheckoutError with Log, PaymentGateway {
    val span = log.span("checkout", ["items": cart.len()]);  // closes on drop
    ...
}
```

Logs are structured (key-value) and emitted as JSON in production and pretty-printed in development. Spans export to OpenTelemetry.

Each entry goes through a pipeline: processors add or drop information, then each sink (a file, stderr, a remote service) writes the entry with its own formatter and minimum level. Keeping the default output and adding a JSON log file:

```tsootr fragment
using Log = Logger.from_env()
    .sink(FileSink.new("logs/app.log", format: JsonFormatter.new(), rotate: some(.Daily)), level: .Info) {
    try server.serve(routes());
}
```

The request-id middleware adds `request_id` to every log line in the request scope through `using Log = Log.with_fields(...)`.

## Configuration

Full API: [std/config](https://github.com/tsootr/lang/blob/main/docs/std/config.md).

```tsootr fragment
@derive(Config)
struct AppConfig {
    @config(env: "PORT", default: 8080)      port: Int,
    @config(env: "DATABASE_URL", secret)     database_url: Str,
    @config(default: 30s)                    request_timeout: Duration,
    log_level: LogLevel = .Info,
}

fn main() -> () fails Error {
    val cfg = try config.load<AppConfig>(file: "app.toml");  // file, then env, then flags
    ...
}
```

Fields marked `secret` are redacted in `Show`/`Debug` output and in logs.

## A complete service

```tsootr no_run
import std/net/http.{Server, Router, Request, Response, Status};
import std/sql.{Db};
import std/sql/postgres;

@derive(Data, Row, Debug, Copy)
struct Note { id: Int, body: Str }

@derive(Data, Validate)
struct NewNote { @validate(len: 1..10_000) body: Str }

@derive(Fake)                    // generates `FakeNotes` for tests
capability trait Notes {
    fn list(self) -> List<Note> fails sql.Error;
    fn create(self, body: Str) -> Note fails sql.Error;
}

struct PgNotes { db: Db }

impl Notes for PgNotes {
    fn list(self) -> List<Note> fails sql.Error =>
        try self.db.query<Note>(sql"SELECT id, body FROM notes ORDER BY id");
    fn create(self, body: Str) -> Note fails sql.Error =>
        try self.db.query_one<Note>(sql"INSERT INTO notes (body) VALUES ({body}) RETURNING id, body");
}

fn routes() -> Router with Notes {
    Router.new()
        .get("/notes", fn(_) => Response.json(try Notes.list()))
        .post("/notes", fn(req) => {
            val input = try req.json<NewNote>();
            try input.validate();
            Response.json(try Notes.create(input.body), status: Status.Created)
        })
}

fn main() -> () fails Error {
    val db = try postgres.connect(env.var("DATABASE_URL") ?? "postgres://localhost/notes");
    using Notes = PgNotes { db } {
        val server = try Server.bind(":8080");
        try server.serve(routes())
    }
}

test "creating then listing notes" {
    using Notes = FakeNotes.new() {
        val app = http.TestClient.new(routes());
        expect(app.post("/notes", json: ["body": "hi"]).status == Status.Created);
        expect_snapshot(app.get("/notes").json())
    }
}
```

[Chapter 20](20-project-link-shortener.md) builds a complete service of this kind step by step, from the database schema to the container image.

The handlers use `try` inside the closures: route closures are `-> Response fails Error`, and the router maps errors to problem responses (`400` for decode and validation errors, `500` for others, configurable).

## Design rationale

- **Templates inside the language, not in a second template language.** Separate template languages need their own syntax, editor support and type checking, and often check nothing until run time. An `html"…"` literal is parsed and type-checked with the rest of the code, components are ordinary functions, and rename and "go to definition" work across templates. The cost is that the compiler must understand HTML, which it already needed for escaping by position.
- **Two attributes (`:for`, `:if`) instead of block tags** keep templates valid-looking HTML that formatters and editors handle, and give logic only one place to live. Anything more complex is ordinary Tsootr code in `{ }`.
- **URLs are a type.** Most HTML injection bugs that escaping doesn't catch are `javascript:` URLs. Requiring `Url` in URL attributes closes that hole at compile time.
