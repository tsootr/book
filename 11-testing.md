# 11. Testing

Testing is a first-class workflow in Tsootr. You don't need a framework, mocks, external runner or extra package:

- `test "name" { }` blocks live next to the code they test.
- `expect` and friends print structural diffs.
- Side effects go through [capabilities](12-capabilities.md), so fakes are a `using` away.
- Concurrency tests can run under a deterministic, replayable scheduler.
- Table, snapshot, property and fuzz tests and benchmarks are built in.

## Test blocks

```tsootr
fn slugify(s: Str) -> Str => s.trim().to_lower().replace(" ", "-");

test "slugify lowercases and joins with dashes" {
    expect(slugify("  Hello World ") == "hello-world")
}
```

- Test blocks may appear in any file. They are compiled only by `tsootr test`, and they can see the private items of their module.
- They can also live in `*_test.tsr` files of the same module, or in `tests/` for black-box tests that see only `export` items.
- A test body is a function `-> () fails Error`, so you can use `try` freely and a returned error fails the test with its context chain.
- Tests run **in parallel** by default, each in its own task. They have no capabilities unless provided, so isolation is the default: no shared filesystem, network or clock.

```
$ tsootr test
  ✓ slugify lowercases and joins with dashes   0.0 ms
  ✗ parses negative numbers                    0.1 ms

── parses negative numbers ── src/num.tsr:41
  expect_eq(parse("-5"), ok(-5))  (line 42)
    actual:   ok(5)
    expected: ok(-5)

1 passed, 1 failed (0.3 ms)
```

## Assertions

| Function | Use |
|---|---|
| `expect(cond)` | the condition must hold; on failure, shows the values inside it |
| `expect_eq(actual, expected)` | structural diff for structs, lists, maps and multi-line strings (requires `Eq + Debug`) |
| `expect_err(f(), pattern)` | the call must fail with an error matching `pattern` |
| `expect_ok(f())` | returns the success value, or fails the test with the error |
| `expect_some(opt)` | returns the value, or fails the test when it is `none` |
| `expect_panics(fn() => f(), "msg")` | the function must panic with a message containing `"msg"` |
| `expect_approx(a, b, tol: 1e-9)` | floats |
| `expect_match(value, pattern)` | pattern match, e.g. `expect_match(res, ok(User { name: "Ada", .. }))` |

These functions exist only in tests. A failing call passed to `expect_ok`, `expect_err`, `expect_eq` or `expect_match` doesn't need `try`: it is captured as a `Result` value, so `expect_err(parse("x"), .Empty)` and `expect_eq(parse("5"), ok(5))` work directly.

When `expect` fails, it shows the values that explain why:

```text
  expect(cart.items.len() == 2 && cart.total() < 500)  (line 12)
    cart.items.len(): 2
    cart.total():     750
```

A failed `expect` doesn't stop the test, so all failures are reported. `require(...)` is the variant that stops, and so do `expect_ok` and `expect_some`, which have no value to go on with. `assert(...)` is for production invariants, not tests.

## Organising tests

```tsootr
test group "cart" {
    fn fixture() -> Cart => Cart.with_items([Item.apple(), Item.pear()]);

    test "total sums item prices" {
        expect(fixture().total() == Money.eur(350))
    }

    test "empty cart has zero total" {
        expect(Cart {}.total() == Money.eur(0))
    }
}
```

- `test group` nests and namespaces tests ("cart / total sums item prices"). Ordinary functions declared inside act as fixtures.
- Setup and teardown use normal RAII and `defer`: a fixture returns a value whose `Drop` cleans up.
- Attributes: `@skip("reason")`, `@only` (a run on CI fails while one is left in), `@slow`, `@integration`, `@timeout(5s)`, `@flaky(retries: 2)` (reported separately so it can't hide). The [reference](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#tests--attributes-of-tests) describes each one.

## Table tests

```tsootr
test "parse_port" for (input, want) in [
    ("80",     ok(80)),
    ("65535",  ok(65535)),
    ("",       err(ParseError.Empty)),
    ("8x",     err(ParseError.BadDigit(at: 1, char: 'x'))),
    ("70000",  err(ParseError.Overflow)),
] {
    expect_eq(parse_port(input), want)
}
```

Each row is reported as its own sub-test, with the row in its name: `parse_port [input="8x"]`.

## Fakes through capabilities

```tsootr
test "expired tokens are rejected" {
    val clock = FakeClock.at("2026-03-01T00:00:00Z");
    using Clock = clock {
        val token = issue_token(user_id: 7, ttl: 1h);
        clock.advance(2h);
        expect_err(verify(token), .Expired)
    }
}

test "rate client retries on 503" {
    val net = FakeNet.new()
        .respond("GET https://api.rates.io/eur", [
            Response.status(Status.ServiceUnavailable),
            Response.json(["usd": 1.08]),
        ]);
    using Net = net, Clock = FakeClock.epoch() {     // retries back off on the fake clock: instant
        expect_eq(try fetch_rate("eur"), 1.08);
        expect(net.requests().len() == 2)
    }
}
```

User-defined capabilities ([12](12-capabilities.md#user-defined-capabilities-dependency-injection)) get generated fakes with `@derive(Fake)`:

```tsootr
@derive(Fake)
capability trait PaymentGateway {
    fn charge(self, card: CardToken, amount: Money) -> ChargeId fails PaymentError;
}

test "order is not created when payment fails" {
    val pay = FakePaymentGateway.new().on_charge(fn(_, _) => fail .Declined);
    using PaymentGateway = pay, OrderRepo = InMemoryOrderRepo.new() {
        expect_err(checkout(cart()), .PaymentDeclined);
        expect(OrderRepo.count() == 0);
        expect(pay.calls.charge.len() == 1)
    }
}
```

## Snapshot tests

```tsootr no_run
test "invoice renders" {
    expect_snapshot(render_invoice(sample_invoice()))
}
```

The first run writes `__snapshots__/invoice_renders.snap`. Commit the file with the test. Later runs compare against it and show a diff. `tsootr test --update-snapshots` accepts the changes. Snapshots work for any `Debug` value, rendered pretty-printed, as well as for strings, JSON and HTTP responses.

## Property-based tests

```tsootr
test "encode then decode is identity" for (u: User) in any {
    expect_eq(try json.decode<User>(json.encode(u)), u);
}

test "sort is idempotent" for (xs: List<Int>) in any {
    expect_eq(xs.sorted().sorted(), xs.sorted())
}
```

A property test says what holds for *every* input, and the test runner looks for an input that breaks it. `for (x: T) in any` runs the body for 100 generated values of `T`. The type needs an implementation of `Arbitrary`: the numbers, texts, collections and tuples have one, and `@derive(Arbitrary)` gives one to your own type.

When an input fails, the runner **shrinks** it: it tries simpler inputs for as long as the test fails in the same way, and shows only the simplest one. Here a function that should sort a list also drops equal items:

```tsootr
fn sorted(xs: List<Int>) -> List<Int> => Set.of(xs.copy()).to_list().sorted();

@skip("fails on purpose")
test "sorting keeps every item" for (xs: List<Int>) in any {
    expect_eq(sorted(xs).len(), xs.len());
}
```

```text
── sorting keeps every item ── src/main.tsr:4
  fails for:
    xs: [0, 0]
  expect_eq(sorted(xs).len(), xs.len())  (line 5)
    actual:   1
    expected: 2
  input 2 of 100, made smaller in 7 steps
```

Choose the inputs more precisely in two ways:

```tsootr
import std/testing/gen;

fn discount(total: Int, percent: Int) -> Int => total - total * percent / 100;

test "a discount never raises the price" for percent in gen.range(0..101) {
    expect(discount(2000, percent) <= 2000);
}

test "half of an even number" for (n: Int) in any where n % 2 == 0 {
    expect_eq(n / 2 * 2, n);
}
```

- A **generator** from [`std/testing/gen`](https://github.com/tsootr/lang/blob/main/docs/std/testing.md#property-test-generators) makes only the values you want: numbers in a range, texts of some characters, lists of a length.
- A **`where` clause** leaves out inputs. Use it when most inputs fit: a test that has to leave out more than ten for each one it needs fails, because it tests too little.

A call in the test that breaks a `requires` clause leaves the input out as well ([16](16-contracts.md#contracts-and-testing)).

The inputs are the same on every run, so a test that passes keeps passing until the code changes. To look further, run `tsootr test --seed random --cases 10000`; a failure prints the `--seed` that repeats it. `@cases(1000)` gives one test more inputs. The rules are in the [reference](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#tests--property-tests).

## Checking that behaviour did not change

A rewrite that is supposed to change nothing (a simplification, an optimisation, a refactor by an AI assistant) is hard to review by reading, and the existing tests only cover the cases somebody thought of. Two tools compare behaviour directly, by running both sides on the same generated inputs:

| Question | Use |
|---|---|
| does this function still do what it did before my change? | `tsootr equiv`, a command: nothing to write (*planned*) |
| do these two implementations of a trait behave the same? | `expect_equivalent`, in a test that stays in the project |

Both look for a **difference**. Finding one is certain: they print an input that shows it. Finding none is evidence, not proof, because only the generated inputs were tried.

### Old and new version of a function: `tsootr equiv`

*Planned.* `tsootr equiv` finds the functions whose body changed since a git revision, builds both versions, and runs them on the same inputs:

```
$ tsootr equiv --base main
different      shop/pricing.discount
  input:   total = 0.00, percent = 10
  main:    ok(0.00)
  now:     err(EmptyTotal)
  replay:  tsootr equiv shop/pricing.discount --base main --seed 0x5eed
no difference  shop/pricing.round_total   (12000 inputs)
not checked    shop/orders.place          needs capability `Payments`
```

- **Inputs** are generated and shrunk as in property tests. A function's `requires` clauses discard invalid ones.
- **Compared**: the returned value or the error, the final value of each `mut` parameter, and whether the function panicked. Speed is not compared: use [benchmarks](#benchmarks).
- **Capabilities**: `Clock`, `Rand`, `Env` and `Fs` are replaced by their fakes, in the same starting state for both versions, and the files left in `Fs` are compared too.
- **Not checked**, with the reason: a function whose signature, or a type in it, changed; a generic function; a parameter type without `Arbitrary`; a result type without `Eq`; any other capability. Read these changes by hand, or cover them with a test.

A reported difference isn't always a bug: a bug fix changes behaviour on purpose. The command tells you what changed, and you decide whether you meant it. That is why `tsootr ci` doesn't run it. The flags are in [CLI reference](https://github.com/tsootr/reference/blob/main/cli.md#tsootr-equiv-flags).

### Two implementations of a trait: `expect_equivalent`

Tests that use a fake are only as good as the fake. If the in-memory repository accepts a duplicate email and the real database refuses it, the tests pass and production fails. `expect_equivalent` runs the same random sequences of method calls on two implementations and fails on the first call that answers differently:

```tsootr fragment
@integration
test "the in-memory repository behaves like PostgreSQL" with Net, Env, Fs {
    expect_equivalent<UserRepo, UserId>(
        fn() => InMemoryUserRepo.new(),
        fn() => PgUserRepo { db: try testing.postgres(migrations: "migrations") },
        cases: 50)
}
```

```
the implementations differ after 2 calls:
  1. insert(NewUser { email: "a@b.c", name: "" })   left: ok(User { id: #1, … })   right: ok(User { id: #1, … })
  2. insert(NewUser { email: "a@b.c", name: "" })   left: ok(User { id: #2, … })   right: err(DuplicateEmail)
```

The sequence is shrunk to the shortest one that shows the difference. The second type argument, `UserId`, names an id type that each implementation generates in its own way: such ids are matched by order of appearance (`#1`, `#2`) instead of by value. The details are in [std/testing](https://github.com/tsootr/lang/blob/main/docs/std/testing.md#comparing-two-implementations).

[Contracts on the trait](16-contracts.md#contracts-on-trait-methods) check each call on its own. `expect_equivalent` also finds differences that only show over several calls, without anyone having to write the rule down.

## Fuzzing

```tsootr no_run
fuzz "request parser never panics" (data: Bytes) {
    _ = Result.of(fn() => http.parse_request(data));   // errors are fine, panics are findings
}
```

*Planned.* `tsootr fuzz <name>` runs coverage-guided fuzzing (libFuzzer-compatible) and saves the corpus in `fuzz/<name>/`. `tsootr test` re-runs every corpus entry as an ordinary regression test. Contracts ([17](17-tooling-and-ai.md#contracts)) act as additional oracles during fuzzing.

## Testing concurrent code

`tsootr test` runs each test's tasks under the **deterministic scheduler** when the test is marked `@deterministic`, or when you pass `--deterministic` (CI default):

- Execution is single-threaded and the interleaving is chosen by a seeded PRNG.
- Fake time: `sleep(10m)` completes instantly once every task is blocked (with `FakeClock`).
- Tasks, `spawn` and shared state with `Mutex` are taught in [chapter 13](13-concurrency.md); this section is for when you get there.
- `--explore=1000` (*planned*) runs the test under 1000 different interleavings. Each failure prints its seed, and `tsootr test --seed 0x5eed...` replays it exactly.

```tsootr
@deterministic
test "two concurrent withdrawals never overdraw" {
    val acct = SyncSharedPtr.new(Mutex.new(Account { balance: 100 }));
    scope {
        spawn withdraw(acct, 80);
        spawn withdraw(acct, 80)
    }
    expect(acct.lock(fn(a) => a.balance) >= 0)
}
```

## HTTP and integration tests

```tsootr no_run
# fn routes() -> http.Router => http.Router.new();
test "POST /users validates email" {
    val app = http.TestClient.new(routes());    // in-memory, no sockets
    val res = app.post("/users", json: ["email": "nope"]);
    expect(res.status == Status.UnprocessableEntity);
    expect_snapshot(res.json())
}

@integration
test "against real postgres" with Net, Env {
    val db = try testing.postgres();   // starts a throwaway container, dropped at the end
    expect(try db.query_one<Int>(sql"SELECT 1") == 1)
}
```

`tsootr test` skips `@integration` tests unless you pass `--integration`.

## Doc tests

Code blocks in `///` doc comments are compiled and run as tests. An `// Output:` comment at the end of a block is checked against what the code prints. Documentation therefore cannot rot. The same rules check the code blocks of Markdown documentation with `tsootr test --docs`, including blocks marked `no_run` (compiled only) and `compile_fail` (must be rejected); see [doc tests](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/doc-tests.md).

```tsootr
/// Returns the n-th Fibonacci number.
///
/// ```tsootr
/// println(fib(10));
/// // Output: 55
/// ```
fn fib(n: Int) -> Int {
    if n < 2 { n } else { fib(n - 1) + fib(n - 2) }
}
```

## Benchmarks

```tsootr no_run
bench "json encode 1k users" {
    val users = sample_users(1000);          // setup, not measured
    measure {
        _ = json.encode(users)
    }
}
```

*Planned.* `tsootr bench` reports time per iteration, allocations and bytes allocated per iteration. `--save base` and `--compare base` detect regressions.

## Coverage, mutation testing, and leak checks

*Planned.*

- `tsootr test --coverage` gives line and branch coverage (lcov/HTML).
- `tsootr test --mutate` mutates operators and constants and reports mutants that survive, i.e. code your tests don't really check.
- `tsootr test --leaks` reports `SharedPtr` cycles and tasks still alive at the end of a test.

## Design rationale

- **Tests next to code** (Rust, Zig) shorten the edit–test loop, and both humans and AI agents find the tests without searching.
- **Capabilities instead of mocks**: you never have to change production code to make it testable. Because tests start without capabilities, unit tests are hermetic.
- **Determinism as a feature**: flaky concurrent tests are the main reason teams stop trusting their test suites. A replayable scheduler and fake time address that directly.
- **AI-assisted workflows**: a fast, structured `tsootr test --json` output (failing expression, values, diff, location) lets an agent fix code in a tight loop.
