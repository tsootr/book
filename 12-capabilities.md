# 12. Capabilities: effects you can replace

Code that reads the clock, calls the network or touches the disk is hard to test, because the behaviour depends on the outside world. The usual workarounds, such as passing every dependency by hand through many layers of calls, or replacing functions globally while a test runs, are verbose or fragile. Tsootr builds it into the language:

> A function that performs a side effect declares the **capability** it needs in its signature with `with`. Callers either have that capability themselves or **provide** an implementation with `using`.

```tsootr
fn greeting() -> Str with Clock {
    val hour = Clock.now().hour();
    if hour < 12 { "Good morning" } else { "Good afternoon" }
}

test "greets in the morning" {
    using Clock = FakeClock.at("2026-01-01T09:00:00Z") {
        expect(greeting() == "Good morning")
    }
}
```

No mocks, no interfaces threaded by hand through ten layers, no global state. (`test "…" { … }` declares a test, and `expect` checks a condition inside it: see [11](11-testing.md).)


> The exact rules of this chapter are in the reference: [capabilities](https://github.com/tsootr/lang/blob/main/docs/reference/capabilities.md). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## What a capability is

A capability is a **trait** marked `capability`:

```tsootr fragment
capability trait Clock {
    fn now(self) -> Time;
    fn monotonic(self) -> Instant;
    fn sleep(self, d: Duration) -> ();
}
```

Inside a function declared `with Clock`, the name `Clock` denotes the current implementation, so you call `Clock.now()`. The implementation is passed implicitly, as a hidden parameter.

## Standard capabilities

| Capability | Covers | Real impl | Test impl |
|---|---|---|---|
| [`Clock`](https://github.com/tsootr/lang/blob/main/docs/std/time.md) | wall clock, monotonic time, `sleep`, timers | `SystemClock` | `FakeClock` (manual `advance(5s)`) |
| [`Net`](https://github.com/tsootr/lang/blob/main/docs/std/net.md) | TCP/UDP/TLS/DNS, HTTP client | `SystemNet` | `FakeNet` (in-memory hosts, scripted responses) |
| [`Fs`](https://github.com/tsootr/lang/blob/main/docs/std/fs.md) | files and directories | `SystemFs` | `MemFs` |
| [`Env`](https://github.com/tsootr/lang/blob/main/docs/std/os.md) | environment variables, args, cwd | `SystemEnv` | `MapEnv` |
| [`Rand`](https://github.com/tsootr/lang/blob/main/docs/std/os.md) | randomness | `SystemRand` (CSPRNG) | `SeededRand.new(seed)` |
| [`Log`](https://github.com/tsootr/lang/blob/main/docs/std/log.md) | structured logging, tracing spans | `Logger` (`Logger.from_env()`) | `CaptureLog` (assertable) |
| [`Stdio`](https://github.com/tsootr/lang/blob/main/docs/std/io.md) | stdin/stdout/stderr (`println` needs it) | `SystemStdio` | `CaptureStdio` |
| [`Process`](https://github.com/tsootr/lang/blob/main/docs/std/os.md) | signals, exit | `SystemProcess` | none yet |
| [`Programs`](https://github.com/tsootr/lang/blob/main/docs/std/os.md#other-programs-command-capability-programs) (import it from `std/os`) | starting other programs | `SystemPrograms` | `FakePrograms` |
| [`Metrics`](https://github.com/tsootr/lang/blob/main/docs/std/metrics.md) | counters, gauges, histograms | `PromMetrics` / `OtlpMetrics` | `CaptureMetrics` |
| [`Gpu`](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md) | GPU devices, memory and kernel launches | `SystemGpu` | `CpuGpu` (runs kernels on the CPU, checks races) |

`Std` is an alias for the full set: `with Std`.

### Two ways to call a capability: `Log.info` and `log.info`

Most code in this book writes `log.info(…)` or `fs.read_to_str(…)` in lowercase, with no import for `log` or `fs`. These are two different names:

- **`Log`** is the capability. It can be used only in code that holds it, through `with Log` or inside `using Log = … { }`. There it names the implementation currently provided.
- **`log`** is a lowercase alias that the prelude (the names every file sees without an import, [10](10-modules-and-packages.md#modules)) provides. Its functions call the current `Log`: `log.info(…)` is exactly `Log.info(…)`.

```tsootr
fn handle(path: Str) -> () with Log {
    log.info("request", ["path": path]);    // same call as Log.info(…)
}
```

`with Log` doesn't create the name `log`, which exists in every file. (A variable of your own named `log` would hide it in its scope, [02](02-basics.md#scoping-rules).) It gives the function the right to call it. Without `with Log`, the call is an error like any other call that needs the capability:

```tsootr compile_fail E1001
fn handle(path: Str) -> () {
    log.info("request", ["path": path]);    // error[E1001]: `handle` requires capability `Log`
                                            //   help: add `with Log` to the signature of `handle`
}
```

The lowercase aliases are `fs`, `net`, `env`, `rand` and `log` ([prelude](https://github.com/tsootr/lang/blob/main/docs/std/prelude.md#capabilities-and-their-module-aliases)). The other capabilities have none: write `Clock.now()`, and use `println` for `Stdio`.

Use the lowercase form for ordinary calls. Use the capability name when you need the implementation itself, for example to wrap it: `using Log = Log.with_fields(…)` ([below](#providing-capabilities-using)).

## Rules

1. **Declaration.** A function that calls something requiring capability `C` must either declare `with C` itself or provide `C` with `using`. The compiler checks this transitively, and the error names the call chain:

   ```
   error[E1001]: `fetch_rates` requires capability `Net`
     --> src/rates.tsr:14:5
      |
   14 |     http.get(url).send()
      |                   ^^^^ `send` uses `Net`
      = help: add `with Net` to the signature of `fetch_rates`
   ```

2. **`main` holds `Std`, or what its clause names.** It is the root of the program, where real implementations are wired in. With a clause, `fn main() -> () with Net, Stdio`, the program can use these capabilities and no others ([below](#the-rights-of-a-program)).
3. **Tests hold nothing by default.** A test that calls code needing `Net` without a `using Net = ...` fails at compile time, which makes accidental network calls in unit tests impossible. `@integration` tests may opt in to real capabilities with `test "x" with Net { ... }`.
4. **Pure by default.** A function with no `with` clause cannot perform I/O, read the clock or use randomness. That makes it deterministic and trivial to test, cache or parallelise.
5. **Closures capture the context.** A closure created where `Clock` is available keeps that `Clock`. A higher-order function like `List.map` therefore doesn't need to be polymorphic over effects: `xs.map(fn(x) => fetch(x))` works inside a `with Net` function.
6. **Tasks inherit context.** `spawn` passes the current capabilities to the task.
7. **Methods** declare capabilities like functions: `fn save(self) -> () fails DbError with Db`.
8. **A value keeps what its `impl` needs.** When a method of an `impl` needs a capability that its trait doesn't mention, the `impl` block declares it: `impl Drop for TempFile with Stdio`. Creating a `TempFile` then needs `Stdio`, and the value keeps that implementation for its methods. Whoever calls the methods, or destroys the value, needs nothing. The [next section](#capabilities-that-a-value-keeps) shows it.

## Capabilities that a value keeps

A trait says what its methods do for *every* type, so it can't list the capabilities that one type happens to need. `Drop` is the clearest case: destroying most values needs nothing, but destroying this one deletes a file:

```tsootr fragment
struct TempFile { path: Path }

impl TempFile {
    fn create(path: Path) -> TempFile fails FsError with Fs {
        try fs.write(path, "");
        TempFile { path }      // creating the value needs `Fs`
    }
}

impl Drop for TempFile with Fs {            // `drop` uses the `Fs` that the value keeps
    fn drop(mut self) -> () { fs.remove(self.path) catch {} }
}
```

The value keeps the implementation that was current when it was created, as a closure does. A `TempFile` created in a test under `using Fs = MemFs.new() { … }` is therefore deleted from that `MemFs`, wherever it is destroyed, and a test never deletes a real file by accident.

The implementation of a capability follows the same rule. A `UserRepo` that writes a log line for each query is an `impl UserRepo for LoggedRepo with Log`. It uses the `Log` of the place that created it, and the functions `with UserRepo` never mention `Log`. This is how a capability *hides* lower-level effects behind an interface of the application.

The `with` clause of an `impl` is allowed only in the module that declares the type, because it changes what creating a value needs.

## Providing capabilities: `using`

```tsootr
using Clock = FakeClock.at("2026-06-01T12:00:00Z") {
    // everything called in this block sees the fake clock
}
using Net = FakeNet.new()
        .respond("GET https://api.rates.io/eur", [Response.json(["usd": 1.08])]),
      Log = CaptureLog.new() {
    val r = try fetch_rate("eur");
    println(r);
}
// Output: 1.08
```

`using` can also *wrap* the current implementation, for example to add latency or a request id to every log line:

```tsootr fragment
using Log = Log.with_fields(["request_id": req.id]) {
    try handle(req)
}
```

## User-defined capabilities: dependency injection

Application dependencies (database, cache, mailer, payment gateway) use the same mechanism, so dependency injection needs no framework:

```tsootr
capability trait Mailer {
    fn send(self, to: Email, subject: Str, body: Str) -> () fails MailError;
}

capability trait UserRepo {
    fn find(self, id: UserId) -> Option<User> fails DbError;
    fn insert(self, u: NewUser) -> User fails DbError;
}

fn register(input: NewUser) -> User fails RegisterError with UserRepo, Mailer, Clock {
    val user = try UserRepo.insert(input);
    try Mailer.send(user.email, "Welcome!", "Joined at {Clock.now()}");
    user
}
```

Production wiring, once, in `main`:

```tsootr fragment
fn main() -> () fails Error {
    val url = env.var("DATABASE_URL") ?? fail Error.msg("DATABASE_URL is not set");
    val db = try Postgres.connect(url);
    val smtp = try mail.connect(env.var("SMTP_URL") ?? fail Error.msg("SMTP_URL is not set"));
    using UserRepo = PgUserRepo { db },
          Mailer   = SmtpMailer { smtp } {
        val server = try http.Server.bind(":8080");
        try server.serve(routes())
    }
}
```

`PgUserRepo` and `SmtpMailer` are the application's own implementations, written over the handles that [std/sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md) and [std/mail](https://github.com/tsootr/lang/blob/main/docs/std/mail.md) provide:

```tsootr fragment
struct SmtpMailer { smtp: Smtp }

impl Mailer for SmtpMailer {
    fn send(self, to: Email, subject: Str, body: Str) -> () fails MailError {
        val from = try Address.parse("Shop <noreply@shop.example>");
        _ = try self.smtp.send(Message.new(from, [try Address.parse(to.0)], subject).text(body));
    }
}
```

Test wiring:

```tsootr
test "registration sends a welcome mail" {
    val mails = RecordingMailer.new();
    using UserRepo = InMemoryUserRepo.new(),
          Mailer   = mails,
          Clock    = FakeClock.at("2026-01-01T00:00:00Z") {
        val u = try register(NewUser { email: Email("a@b.c"), name: "Ada" });
        expect(mails.sent().len() == 1);
        expect(mails.sent()[0].to == u.email)
    }
}
```

`std/testing` ships `@derive(Fake)` for capability traits: it generates a recording fake with configurable return values (`fake.on_find(fn(id) => ...)`), so hand-written fakes are rarely needed.

## Capabilities and performance

- In release builds, the compiler devirtualises a capability when one implementation is statically known for a call tree (the usual case in `main`), so calls are direct and inlinable.
- Otherwise a capability costs one indirect call. It is passed in a context register, not as a visible extra argument.
- A function with no `with` clause pays nothing.

## Capabilities in signatures as documentation

Signatures double as a security and review tool:

```tsootr fragment
fn render_invoice(inv: Invoice) -> Html;                    // pure: no I/O possible
fn send_invoice(inv: Invoice) -> () fails MailError with Mailer;  // can only mail
fn sync(inv: Invoice) -> () fails Error with Net, Fs, Clock;      // broad: review carefully
```

### The rights of a program

The clause of `main` says the same about a whole program. This one can read files and print, and nothing in it can open a connection, however deep in a dependency the code is:

```tsootr
fn main() -> () with Fs, Stdio {
    println(fs.exists("no/such/file"));
}
// Output: false
```

When a new version of a dependency suddenly needs `Net`, the program doesn't compile any more:

```tsootr compile_fail E1001
fn main() -> () with Fs, Stdio {
    // error[E1001]: `main` requires capability `Env`
    println(env.args().len());
}
```

A `main` without a clause holds every capability. `tsootr audit --caps` shows which ones a program uses, and the clause that would be enough. It also lists the packages with system code or functions of C, because the compiler can't check what those do ([reference](https://github.com/tsootr/lang/blob/main/docs/reference/tool.md#what-a-package-may-do)).

The implementations of the system, such as `SystemFs`, can be named only in `main` and in `@integration` tests. A function that could name them would get round the capabilities that its caller provides.

## Design rationale

- This is a pragmatic version of **algebraic effects** (Koka, Effekt, OCaml 5) and **context parameters** (Scala 3, Kotlin context receivers): you get explicit effects and swappable handlers, without resumable continuations, which are hard to compile efficiently and hard to teach.
- **Testability without architecture astronautics**: the testable design is the default, rather than something you add later with interfaces and DI containers.
- **Captured when a value is created.** The alternative, asking for the capability wherever a method runs, doesn't work for `drop`: a list that is cleared destroys its elements without knowing what they need. Storing the implementation in an ordinary field would work, but every constructor would have to pass it along. Capturing at the creation keeps the cost visible in one place, the signature of the function that creates the value.
- **AI-friendliness**: a signature tells an assistant (or reviewer) exactly what a function may do to the outside world, and the compiler guarantees it.

> **Open question:** should `Alloc` (allocation) and `Panic` be tracked capabilities for a "no-alloc / no-panic" subset? Not planned for v1.
