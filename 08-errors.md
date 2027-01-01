# 8. Errors and optional values

Tsootr separates three kinds of "something went wrong":

| Kind | Mechanism | Example |
|---|---|---|
| Absence of a value | `Option<T>` (optional) | map lookup, first element |
| **Expected failure** the caller should handle | `fails E` clause, `try`/`catch` | network down, invalid input, not found |
| **Bug** (broken invariant) | panic | index out of bounds, overflow, `unreachable()` |

There are no exceptions. Every expected failure is visible in the function's signature, and every call that can fail is marked.


> The exact rules of this chapter are in the reference: [errors](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#errors). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Optionals: `Option<T>`

```tsootr
# val users = sample_users();
# val email = "ada@example.com";
val found: Option<User> = users.find(fn(u) => u.email == email);
val name = found?.name ?? "anonymous";         // optional chaining + default
println(name);
// Output: Ada
```

- `Option<T>` is an ordinary variant with `some(T)` and `none`. There is no `T?` shorthand: the type is always written out, so absence is visible in every signature.
- A plain `T` converts to `Option<T>` implicitly at a typed position: `val x: Option<Int> = 5;`, or `return user;` in a function returning `Option<User>`. Only `none` is written explicitly.
- `?.` propagates absence: `a?.b?.c` is `none` if any link is `none`.
- Methods: `map`, `and_then`, `filter`, `map_or`, `is_some`, `is_none`, `ok_or(err)` (converts to `Result<T, E>`).

### Handling absence

There is **no unwrap**: no postfix `!`, no `.unwrap()`, no `.expect()`. An `Option<T>` can't be used as a `T` until the code says what happens when the value is missing. There are five ways to do that:

```tsootr fragment
// 1. A default (the right-hand side runs only when needed)
val name = found?.name ?? "anonymous";

// 2. Bind it if present
if found is some(u) { greet(u); }

// 3. Early exit, then use the value for the rest of the block
guard found is some(u) else { return Response.status(Status.NotFound); }

// 4. Turn absence into an error
val user = found ?? fail UserError.NotFound(id: id);

// 5. Propagate absence, inside a function returning Option<…>
fn manager_email(id: UserId) -> Option<Str> {
    val user = try users.find_by_id(id);
    try user.manager?.email
}
```

`match` works too (`some(u) => …, none => …`). The right-hand side of `??` may diverge: `?? return`, `?? continue`, `?? fail …`.

When absence really is impossible and would mean a bug, say so, and give a reason:

```tsootr
# val users = sample_users();
val admin = users.find(fn(u) => u.is_admin) ?? panic("seed data always contains an admin");
```

The reason appears in the panic message, the code is easy to search for and to review, and the `panic-on-absence` lint warns about it outside `main` and tests. Tests have their own helper: `val u = expect_some(found);` fails the test (rather than panicking) when the value is missing.

## Failing functions: `fails`

A function that can fail declares its error types in a **`fails` clause**, next to its other signature clauses:

```tsootr
@derive(Copy, Error, Debug)
variant ParseError {
    @{ msg: "empty port" }               Empty,
    @{ msg: "bad digit {char} at {at}" } BadDigit(at: Int, char: Char),
    @{ msg: "port above 65535" }         Overflow,
}

fn parse_port(s: Str) -> Int
    fails ParseError
{
    if s.is_empty() { fail .Empty; }
    mut n = 0;
    for i, c in s.chars().enumerate() {
        guard c.to_digit() is some(d) else { fail .BadDigit(at: i, char: c); }
        n = n * 10 + d;
        if n > 65535 { fail .Overflow; }
    }
    n                                   // success values are returned as-is, no wrapper
}
```

- The return type (`-> Int`) describes success only. The `fails` clause describes failure. A short signature may stay on one line: `fn parse_port(s: Str) -> Int fails ParseError {`.
- Signature clauses always come in this order (the formatter enforces it, with one clause per line when the signature is multi-line): `-> T`, `fails …`, `with …`, `where …`, `requires …`, `ensures …`.
- `fail e` returns the error `e` from the current function. It has type `Never`, so it can appear in any expression position (`x ?? fail .Missing`).
- Reaching the end of a `-> () fails E` function is success.

### Several error types

A function may fail with several error types. Its **error set** is their union, and order doesn't matter:

```tsootr
impl Account {
    fn withdraw(mut self, amount: Int) -> ()
        fails    InsufficientFunds, InvalidAmount
        requires positive(amount)
        ensures  self.solvent()
    {
        if amount > self.balance { fail InsufficientFunds { missing: amount - self.balance }; }
        self.balance -= amount;
    }
}
```

`fail e` requires the type of `e` to be in the error set, or convertible to exactly one of its types through `From`.

### Every failing call is marked

A call to a failing function must be marked in one of two ways. An unmarked call is a compile error (`E0701: unhandled failure`).

| Form | Meaning |
|---|---|
| `try f()` | propagate: on error, return it from the current function |
| `f() catch …` | handle it right here |

This applies everywhere, including the tail of a function: `fn find(…) -> User fails DbError { try db.query_one(…) }`. Because every exit point is marked, a reader (or an AI assistant) sees every place where control can leave a function, without looking up the callee.

### Propagating with `try`

`try expr` evaluates `expr`. On success it yields the value. On error it returns the error from the enclosing function. Every error type `expr` can fail with must be in the caller's error set, or convertible to one of its types (see [error conversion](#error-conversion)).

```tsootr
fn load_config(path: Path) -> Config
    fails ConfigError
    with  Fs
{
    val text = try fs.read_to_str(path);           // FsError, Utf8Error → ConfigError
    val cfg  = try toml.decode<Config>(text);      // TomlError → ConfigError
    try cfg.validate();
    cfg
}
```

`try` is a prefix keyword, not a postfix `?`, so the places where control can leave the function stand out when you read the code. `?` is reserved for optionals.

In an `Option<T>`-returning function, `try` also works on optionals: `try map[k]` returns `none` from the function if the key is absent.

### Handling with `catch`

`catch` handles the failure right where it occurs. It comes in three forms:

```tsootr fragment
// 1. Default value
val port = parse_port(s) catch 8080;

// 2. Binding the error, block must produce a T or diverge
val checked_port = parse_port(s) catch e {
    log.warn("bad port {s}: {e}, using default");
    8080
};

// 3. Arms, like `match`, over the error set
val user = repo.find(id) catch {
    .NotFound   => return Response.status(Status.NotFound),
    .Db(inner)  => fail ApiError.Internal(inner),
};
```

When the error set has several types, arms match by **type** or **case**. A case name is qualified only when it would be ambiguous:

```tsootr
# mut account = Account { id: AccountId(1), balance: 10 };
# val amount = 50;
account.withdraw(amount) catch {
    InsufficientFunds { missing } => notify_low_balance(missing),
    InvalidAmount                 => panic("validated earlier"),
};
```

The `catch` arms must be exhaustive over the error set. `e => …` catches everything that remains.

### Errors as values: `Result<T, E>`

Sometimes a failure must be stored or passed around instead of handled immediately, for example collected in a list or sent through a channel. The prelude variant `Result<T, E>` (`ok(T)`, `err(E)`) serves that purpose:

```tsootr
# val inputs = ["80", "8x"];
val results: List<Result<Int, ParseError>> = inputs.map(fn(s) => Result.of(fn() => parse_port(s)));
for r in results {
    match r {
        ok(port)  => println("port {port}"),
        err(e)    => println("invalid: {e}"),
    }
}
val first = try results[0].copy().get();     // `get()` fails with E: back to a failing call
// Output:
// port 80
// invalid: bad digit x at 1
```

`Result.of(fn() => f())` captures a failing call, and `r.get()` turns the value back into one. `Task<T, E>` from `spawn` works the same way: `task.join() -> T fails E` ([13](13-concurrency.md)). There is no special syntax for result types: failure belongs in the `fails` clause, and `Result` is an ordinary type.

### Error polymorphism

Functions that take another function as a parameter can fail with whatever that function fails with. A generic parameter (a placeholder for a type, [09](09-traits-and-generics.md#generics)) in a `fails` clause is inferred at each call:

```tsootr fragment
impl<T> List<T> {
    fn map<U, E>(self, f: fn(T) -> U fails E) -> List<U>
        fails E
    { ... }
}

val lengths = names.map(fn(n) => n.len());                  // E = Never: no `try` needed
val ports = try inputs.map(fn(s) => parse_port(s));          // E = ParseError: must be marked
```

`E = Never` means the call can't fail, so it needs no marking. All standard functions that run their closure at once (`map`, `filter` and `fold` on a list, `for_each`, `Mutex.lock`, `scope`, `timeout`, …) are error-polymorphic. The lazy adapters of an iterator aren't, because they only store the closure ([std/iter](https://github.com/tsootr/lang/blob/main/docs/std/iter.md#consumers-run-the-iterator)). That avoids the classic checked-exceptions problem where callbacks can't fail.

Note the asymmetry with [capabilities](12-capabilities.md). A closure *captures* the capabilities available where it was created, but its errors always *propagate* to whoever calls it. A capability is an ambient resource, while an error is a result the caller has to react to.

### Optional + failing

A function can return an optional value and also fail: `fn find(id: UserId) -> Option<User> fails DbError`. `try` handles the failure, and `?.`, `??` and `is some(x)` handle the absence.

## Designing error types

Any type can be an error if it implements the `Error` trait: `Show` (the message for people) and `Debug` (the text for programmers, `{e:?}`), plus optional `source()` (the underlying cause) and `code()` (a stable machine-readable code). In practice you never implement it by hand: `@derive(Error, Debug)` generates it, with `Show` (see [attributes and `derive`](05-structs-and-variants.md#attributes-and-derive)). Because every error has `Debug`, an error that keeps another one, `Internal(cause: Error)`, can derive it as well. Write `Debug` by hand when a field must not appear in a log.

In a web service, an error is not just a message. It is **data** that travels to the caller: a handler matches on it, a client reads its fields in a JSON response, a log entry records it. This section shows the pattern from the declaration to the HTTP response.

### Data and attributes

An error type holds two kinds of information:

- **Data** differs in every error value: *which* account was not found, *how much* money is missing. It goes in fields, as in any struct or variant.
- **Attributes** describe the case itself and are the same for every value of it: the message template, the HTTP status. They go in an attribute block `@{ … }` on the line **above** the case, like every attribute ([05](05-structs-and-variants.md#attributes-and-derive)).

```tsootr fragment
@derive(Error, Debug)
variant AccountError {
    @{ msg: "account {id} not found" }
    NotFound(id: AccountId),

    @{ msg: "insufficient funds: {missing} missing" }
    InsufficientFunds(missing: Money),
}
```

`NotFound(id: AccountId)` declares the data: each `NotFound` error carries an `id`. `@{ msg: "…" }` gives it the `msg` attribute: every `NotFound` error has this message, with `{id}` replaced by the value's `id`.

**Where the attribute names come from.** Each derive listed in `@derive(…)` declares the attributes it reads. `Error` reads:

| Attribute | Required | Meaning |
|---|---|---|
| `msg` | yes | the human-readable message. `{field}` inserts a field's value, and the compiler checks that every name exists: `{missin}` is an error. |
| `code` | no | a stable machine-readable code (see [stable codes](#stable-codes)). Defaults to the case name in snake_case. |
| `source` | no | the field that holds the underlying error (see [error conversion](#error-conversion)) |

An attribute that no listed derive reads is an error that lists the valid names, as are a missing required attribute and a value of the wrong type. Attribute values must be constants known at compile time. ([15](15-metaprogramming.md#attributes) explains how a derive declares and reads its attributes.)

### Struct errors

An error that stands on its own is a struct. Its attributes go above it:

```tsootr
@derive(Error, Debug)
@{ msg: "insufficient funds: {missing} missing" }
struct InsufficientFunds {
    missing: Money,
}

@derive(Error, Debug)
@{ msg: "amount must be positive, got {amount}" }
struct InvalidAmount {
    amount: Money,
}
```

`fail` takes an ordinary value of the error type. For a struct error that is a struct literal:

```tsootr fragment
fail InsufficientFunds { missing: amount - self.balance };   // field computed in place
fail InsufficientFunds { missing };                          // shorthand: a local named `missing`
```

### Variant errors group a domain

When a module has several related failures, group them in one variant. Each case carries its own named data and its own attributes:

```tsootr
@derive(Error, Debug)
variant AccountError {
    @{ msg: "account {id} not found" }
    NotFound(id: AccountId),

    @{ msg: "insufficient funds: {missing} missing" }
    InsufficientFunds(missing: Money),

    @{ msg: "account {id} is frozen" }
    Frozen(id: AccountId, since: Date),

    @{ msg: "storage error", source: cause }
    Storage(cause: DbError),
}

@derive(Error, Debug)
variant AuthError {
    @{ msg: "authentication required" }
    Unauthorized,     // a case without data

    @{ msg: "session expired at {at}" }
    Expired(at: Time),
}
```

Inside a function that `fails AccountError`, the leading-dot form names a case without repeating the variant: `fail .NotFound(id: id);`. The dot form is resolved against the function's error set, and the compiler rejects it when two types in the set have a case of that name.

**Struct or variant?** Use one variant per module or domain (`AccountError`, `OrderError`) for the errors of its public API, so a single `fails` type covers the module. Use standalone structs for errors shared across domains (`RateLimited`) and when a function fails in only one way.

### Reading error data

Callers read the fields by destructuring in `catch` arms, or through the bound error. Here `withdraw` fails with `AccountError`:

```tsootr fragment
account.withdraw(amount) catch {
    .InsufficientFunds(missing) => offer_overdraft(missing),
    .Frozen(id, since)          => log.warn("withdrawal on frozen account {id} (since {since})"),
    e                           => fail e,
};

account.withdraw(amount) catch e {
    log.info("withdrawal refused: {e}");    // prints the `msg` text
    return;
};
```

### Stable codes

Messages are for humans and may change. Clients need something stable to branch on, and that is `code()`. By default it is the case (or struct) name in snake_case (`insufficient_funds`, `not_found`), and the `code` attribute overrides it:

```tsootr fragment
@{ msg: "account {id} is frozen", code: "account_frozen" }
Frozen(id: AccountId, since: Date),
```

Treat codes as part of your public API: renaming a case keeps its code only if you set `code` explicitly.

### HTTP responses: `@derive(Problem)`

`@derive(Problem)` makes an error type produce an [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) `application/problem+json` response, the standard JSON format for HTTP errors. It reads two more attributes:

| Attribute | Default | Meaning |
|---|---|---|
| `status` | `500` | the HTTP status code of the response |
| `private` | `[]` | fields that must never appear in the response |

```tsootr fragment
@derive(Error, Problem, Debug)
variant AccountError {
    @{ status: 404, msg: "account {id} not found" }
    NotFound(id: AccountId),

    @{ status: 422, msg: "insufficient funds: {missing} missing" }
    InsufficientFunds(missing: Money),

    @{ status: 409, msg: "account {id} is frozen", private: [since] }
    Frozen(id: AccountId, since: Date),

    @{ status: 500, msg: "storage error", source: cause }
    Storage(cause: DbError),
}
```

`fail .InsufficientFunds(missing: 30)` in a handler produces:

```
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{
  "type": "https://errors.example.com/insufficient_funds",
  "title": "insufficient funds: 30 missing",
  "status": 422,
  "code": "insufficient_funds",
  "missing": 30
}
```

The mapping rules:

1. `title` is the `msg` text, `code` is `code()`, and `type` is the code appended to the base URI that the router got with `problem_base` (`about:blank` if none).
2. The other fields become extra members of the JSON object, encoded like any `@derive(Data)` value.
3. **Nothing is leaked by accident.** Fields listed in `private` and the `source` field never appear in the response.
4. For any `5xx` status, the response contains only a generic title (`"internal error"`), the code and a `request_id`. The full error, with its context chain and source, is logged with the same request id.

Errors are mapped this way because a handler's error type must implement `IntoResponse` ([14](14-building-a-web-service.md#http-server)). To control the response completely, implement `IntoResponse` by hand instead of deriving `Problem`.

### Validation errors

`@derive(Validate)` generates `fn validate(self) -> () fails ValidationFailed`. Each field's rule is written with a `@validate(…)` attribute on that field ([15](15-metaprogramming.md#attributes)). The standard `ValidationFailed` error collects **every** failing field, not just the first, and maps to a `422` problem response with one entry per field:

```tsootr
@derive(Data, Validate)
struct Withdrawal {
    @validate(range: 1..=1_000_000) amount: Money,
    @validate(len: 1..140)          memo: Str,
}
```

```
{
  "type": "about:blank",
  "title": "validation failed",
  "status": 422,
  "code": "validation_failed",
  "errors": [
    { "field": "amount", "code": "range", "message": "must be between 1 and 1000000" },
    { "field": "memo",   "code": "len",   "message": "length must be between 1 and 140" }
  ]
}
```

`req.json<T>()` runs the validation as it decodes when `T` derives `Validate`, so a handler only ever sees valid bodies.

### A complete handler

```tsootr
fn withdraw_handler(req: Request) -> Response
    fails AccountError, ValidationFailed, http.BadRequest
    with  Accounts
{
    val id = AccountId(try req.param_int("id"));
    val body = try req.json<Withdrawal>();                       // 400 or 422 on a bad body
    mut account = try Accounts.find(id) ?? fail .NotFound(id: id);
    if account.frozen_since is some(since) { fail .Frozen(id: id, since: since); }
    guard body.amount <= account.balance else {
        fail .InsufficientFunds(missing: body.amount - account.balance);
    }
    account.balance -= body.amount;
    try Accounts.save(account);
    Response.json(account)
}
```

`http.BadRequest` (a missing or malformed parameter or body) maps to `400`. Each line that can fail is marked, and each failure becomes a precise response without any mapping code in the handler: `404` with the id, `409` without leaking the freeze date, `422` with the missing amount or the list of invalid fields, and `500` with only a request id for storage errors.

### Guidelines for error types

1. **Data, not strings.** `InsufficientFunds { missing: 30 }` instead of `Error.msg("missing 30")`: callers and clients can act on a field, not on a sentence.
2. **One variant per domain** for public APIs, with `source` cases wrapping lower layers.
3. **Stable codes.** Set `code` explicitly on anything clients depend on.
4. **No secrets in responses.** List internal details in `private`. Credentials and personal data never belong in an error.
5. **Actionable messages.** Say what was wrong and with which value: `"amount must be positive, got -5"`, not `"invalid input"`.

## Conversion, catch-all and evolution

### Error conversion

`try` converts an error automatically when a type in the caller's error set implements `From<SourceError>`, a conversion from the other error type. The `source` attribute generates that conversion:

```tsootr fragment
@derive(Error, Debug)
variant UserError {
    @{ msg: "user {id} not found" }
    NotFound(id: UserId),

    @{ msg: "email {email} already registered" }
    Duplicate(email: Str),

    @{ msg: "database error", source: cause }
    Db(cause: DbError),   // generates From<DbError>
}

fn register(db: Db, email: Str) -> User fails UserError {
    val existing = try db.query_one(sql"SELECT ... WHERE email = {email}");  // DbError → UserError.Db
    ...
}
```

Per-module error variants with `source` cases keep `fails` clauses short as calls go up through layers, so callers don't have to list every low-level error.

### The catch-all `Error`

Applications (as opposed to libraries) often don't care about the precise error type. `fails Error` accepts any error, together with a context chain and a backtrace captured where the error was first created (in debug builds and when `TSOOTR_BACKTRACE=1`). `try … context "…"` adds a line of context while propagating:

```tsootr no_run
fn main() -> () fails Error {
    val cfg = try load_config("app.toml") context "loading configuration";
    try run(cfg);
}
```

```
error: loading configuration
caused by: config.toml:3:7: expected integer for `port`, found "eighty"
```

Library guideline (enforced by the `export-error-type` lint): public library APIs use **concrete** error types, so callers can match on them. Applications use `Error`.

### API evolution

Adding an error type to the `fails` clause of an `export` function is a **breaking change**: callers that handle the errors exhaustively no longer compile. That is intentional, because the caller should have to decide about the new failure. `tsootr semver` flags such changes. To leave room for growth, declare an error variant with `@non_exhaustive`, which forces callers to have an `e => …` arm.

## Panics

A panic signals a bug, never an expected condition:

- index out of bounds, integer overflow, division by zero
- `?? panic("reason")` on absence, `unreachable()`, `todo()`
- failed `assert(...)` and contract violations (`requires`/`ensures`/`invariant` in builds that check them, see [16](16-contracts.md#checking-and-blame))
- `panic("message")`

A panic **unwinds the current task**: it leaves each active function in turn, from the innermost outwards, running `defer` blocks and `Drop` for every value along the way. It then propagates to the enclosing `scope`, which cancels sibling tasks ([13](13-concurrency.md#errors-and-cancellation)). The HTTP server catches panics at the per-request scope and answers `500 Internal Server Error`, so **one buggy request never takes the process down**. A panic that reaches `main` prints a message and backtrace and exits with code 101.

A panic can't be caught with `catch`. The one way to stop it is `isolate(fn() => …)`, which runs the closure in its own task scope and returns `Result<T, TaskPanicked>`: a panic inside becomes `err(p)`. This is how the HTTP server isolates each request, and how a worker keeps one broken job from stopping it (see [16](16-contracts.md#handling-violations)).

## Guidelines (enforced by lints where possible)

1. Use `Option<T>` for absence that is normal and `fails E` for failure the caller should react to.
2. Libraries expose concrete error variants. Applications may use `fails Error` with `try … context "…"`.
3. Handle absence with `??`, `is some`, `guard` or `try`. Reserve `?? panic("reason")` for states that would be bugs, and always write the reason.
4. Don't panic on input from outside the process (requests, files, environment).
5. Make each error case actionable: carry the data needed to produce a useful message.

## Design rationale

- **A `fails` clause instead of an error type mixed into the return type.** The return type describes success, the `fails` clause failure, `with` the side effects and `requires`/`ensures` the contracts. Each concern has its own clause, and they read the same way.
- **Checked errors, minus their known problems.** Java's checked exceptions failed mainly on versioning and scalability ([Hejlsberg](https://www.artima.com/articles/the-trouble-with-checked-exceptions)) and on lambdas. Tsootr addresses these with error conversion through `From`, per-module error variants, `fails Error` for applications and error-polymorphic higher-order functions (as in Swift's typed throws, [SE-0413](https://github.com/apple/swift-evolution/blob/main/proposals/0413-typed-throws.md)). Midori showed that checked errors work well when bugs are kept out of them ([Duffy, *The Error Model*](https://joeduffyblog.com/2016/02/07/the-error-model/)). Tsootr keeps that split: `fails` for expected errors, panics for bugs.
- **Errors as an effect.** Like Nim's `raises` effect, `fails` is tracked the same way as `with`. Both describe what a function can do beyond computing its result.
- **`Option<T>` spelled out, no unwrap.** Kotlin's `!!` and Rust's `unwrap()` are among the most common sources of production crashes in those languages: they make a panic the easiest thing to write. In Tsootr the easy paths (`??`, `guard`, `try`) handle absence, and a panic on absence takes `?? panic("…")` with a written reason.
- **Explicit at both ends**: as explicit as Go's `if err != nil`, with a tenth of the boilerplate.
- **Prefix `try`** (Zig, Swift) instead of postfix `?` (Rust): a `try` at the start of the line is easier to spot than a single character at the end.
- **Panics isolated per task**: a service must survive its own bugs, and structured concurrency gives a natural boundary to catch them at.
