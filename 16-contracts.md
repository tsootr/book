# 16. Contracts

A **contract** is a named, reusable, pure predicate that states what must be true about values. Functions use contracts in `requires` (preconditions) and `ensures` (postconditions), and types use them in `invariant`. The same contract can also be called as an ordinary `Bool` function, so validation logic and specification share one definition.

```tsootr
contract positive(n: Int) = n > 0;

impl Account {
    contract solvent(self) = self.balance >= 0;

    fn withdraw(mut self, amount: Int) -> ()
        fails    InsufficientFunds
        requires positive(amount)
        ensures  self.solvent(), self.balance == old(self.balance) - amount
    {
        if amount > self.balance { fail InsufficientFunds { missing: amount - self.balance }; }
        self.balance -= amount;
    }
}
```

Contracts serve three readers at once:

- **Humans**: they are a precise, checked statement of intent, shown in docs and on hover.
- **The test tools**: property tests and fuzzers use them as input filters and oracles, without extra code.
- **AI assistants**: they give a model a specification to implement against and a check that tells it when it got the code wrong.


> The exact rules of this chapter are in the reference: [contracts](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#contracts). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Declaring contracts

### Expression form

```tsootr
contract at_most_100(n: Int) = n <= 100;
contract non_empty<T>(xs: List<T>) = !xs.is_empty();
export contract valid_email(s: Str) = s.contains('@') && s.len() <= 254
    else "not a valid email address: {s}";
```

- The return type is always `Bool`, and you never write it.
- Generics, bounds and `export` work exactly as they do for functions.
- `else "message"` is optional. The message is an interpolated string that can use the parameters, and it appears in the violation report.

### Block form: a list of clauses

A block contract is a **conjunction**: each line is a clause, all clauses must hold, and each one is checked and reported separately.

```tsootr
contract valid_transfer(from: Account, to: Account, amount: Money) {
    positive(amount.cents);
    from.currency == to.currency  else "currency mismatch: {from.currency} vs {to.currency}";
    from.id != to.id              else "cannot transfer to the same account";
}
```

A violation report names the **failing clause**, not only the contract. Block contracts can't contain statements (assignments, loops, …), only clauses. To compute something first, call a pure helper function.

### Self-form (method contracts)

Contracts declared in an `impl` block take `self` and are called with method syntax:

```tsootr fragment
impl Account {
    contract solvent(self) = self.balance >= 0;
    contract owns(self, card: Card) = card.account_id == self.id;
}

... ensures self.solvent()
... requires acc.owns(card)
```

A contract with `self` is called like a method.

### Contracts on generic and trait types

```tsootr
contract sorted<T: Ord + Copy>(xs: List<T>) = xs.windows(2).all(fn(w) => w[0] <= w[1]);

trait Queue<T> {
    fn len(self) -> Int;
    fn capacity(self) -> Int;
    contract within_capacity(self) = self.len() <= self.capacity();
    fn push(mut self, own x: T) -> ()
        requires self.len() < self.capacity()
        ensures  self.within_capacity();
}
```

## Rules for contract bodies (enforced)

A contract must be safe to evaluate at any point, and must be removable without changing the program. The compiler therefore enforces:

1. **Purity.** A contract has no `with` clause and may call only other contracts and pure functions (functions without `with`).
2. **Read-only parameters.** Only the default (read-only borrow) convention is allowed. `mut` and `own` are errors.
3. **Infallible.** No `fails` clause, no `try`, no `fail`. A contract that panics (index out of bounds, overflow, …) counts as **violated**, and the report includes the panic.
4. **No recursion** through the contract itself (it would risk non-termination during checks). Recursive helpers are fine as ordinary pure functions.

## Using contracts: clause lists

`requires`, `ensures` and `invariant` all accept the same **clause list**. A clause is any `Bool` expression (inline) or a call to a contract (declared), optionally followed by `else "message"`. Clauses are separated by commas or written on separate lines:

```tsootr
fn transfer(mut from: Account, mut to: Account, amount: Money) -> ()
    fails TransferError
    requires valid_transfer(from, to, amount)
    requires from.balance >= amount.cents      else "insufficient funds"
    ensures  from.solvent(), to.solvent()
    ensures  from.balance + to.balance == old(from.balance + to.balance)
{
    from.balance -= amount.cents;
    to.balance += amount.cents;
}
```

Inline and declared clauses mix freely. Extract a clause into a `contract` when it is reused or deserves a name.

### Special names in `ensures`

| Name | Meaning |
|---|---|
| `result` | the success value returned by the function |
| `old(expr)` | `expr` evaluated at function entry, only in builds that check contracts. A value that isn't plain needs a written copy: `old(self.items.copy())` |

They are ordinary values and can be passed to contracts explicitly:

```tsootr fragment
contract conserved(before: Money, after: Money) = before == after;

fn transfer(...) -> ()
    ensures conserved(old(from.balance + to.balance), from.balance + to.balance);

fn sort<T: Ord + Copy>(xs: List<T>) -> List<T>
    ensures sorted(result), result.len() == xs.len();
```

For functions with a `fails` clause, `ensures` is checked **only on success**. See [open questions](#open-questions) for error-path postconditions.

### Type invariants

```tsootr
struct Account {
    id: AccountId,
    balance: Int,
    currency: Currency,
    invariant self.solvent(),
}

struct Percentage {
    value: Float,
    invariant 0.0 <= value && value <= 100.0  else "percentage out of range: {value}",
}
```

Invariants are checked after construction (literal or constructor function) and after every `mut self` method of the type returns. Inside an `invariant`, fields can be named directly (`value`) or through `self`.

The check after a `mut self` method also runs when another method of the type calls it. A helper that leaves the value unfinished for a moment is therefore not a `mut self` method: write it as a function that takes the fields it changes.

## Contracts on trait methods

`requires`/`ensures` on a trait method apply to **every implementation**. An implementation can't add `requires` clauses (that would break callers that rely on the trait's spec), but it may add `ensures` clauses.

This matters especially for [capabilities](12-capabilities.md). The production implementation and the test fake are checked against the same specification, so a fake can't quietly behave differently from production:

```tsootr fragment
capability trait UserRepo {
    fn insert(self, u: NewUser) -> User
        fails DbError
        requires valid_email(u.email)
        ensures  result.email == u.email, result.id.0 > 0;
}
```

These clauses check one call at a time. To compare a fake with the production implementation over whole sequences of calls, use `expect_equivalent` ([11](11-testing.md#two-implementations-of-a-trait-expect_equivalent)).

## Contracts as ordinary functions

Outside clause positions, a contract is a normal pure `Bool` function:

```tsootr fragment
fn sign_up(input: SignUp) -> User fails SignUpError with UserRepo {
    guard valid_email(input.email) else { fail .InvalidEmail(input.email) }
    ...
}
```

The same predicate checks user input (where failure is an expected **error**) and specifies internal APIs (where failure is a **bug**). Only checks in clause position follow the build's checking mode. Explicit calls always run.

The validation derive ([15](15-metaprogramming.md)) accepts contracts too: `@validate(valid_email) email: Str`.

## Checking and blame

| Clause | Checked | A violation blames |
|---|---|---|
| `requires` | at function entry | the **caller** |
| `ensures` | at every successful exit | the **function** |
| `invariant` | after construction and after `mut self` methods | the **type's code** |

A violation is a panic ([08](08-errors.md#panics)) with a report:

```
panic: contract violated: requires `positive(amount)` of `Account.withdraw`
  clause:   n > 0 (contract `positive`, src/contracts.tsr:1)
  values:   amount = -5
  caller:   src/api/payments.tsr:48:17  <- blamed
  callee:   src/bank/account.tsr:22:8
```

**Checking modes** (`tsootr build --contracts=all|export|none`):

| Mode | Default for | Checks |
|---|---|---|
| `all` | debug builds, `tsootr test`, `tsootr fuzz` | every clause |
| `export` | nothing: on request | `requires` of `export` functions (API boundaries). Everything else is compiled out |
| `none` | release builds | nothing. Contracts remain documentation and test oracles |

Because contracts are pure, compiling them out never changes behaviour. The checks help you during development. Later, `tsootr verify` will prove contracts without running the program ([open questions](#open-questions)), and take the place of the checks.

### Handling violations

A contract violation is a **bug**, not an error. It means some code is wrong, and the fix is to change that code. So a violation is not handled like an error: it can't be caught with `catch`, and functions never list it in their `fails` clause. Situations that can really happen, such as invalid user input, a missing record or a network outage, are errors declared with `fails` ([08](08-errors.md)), not contracts.

A violation does not have to bring the whole program down, though. Like every panic, it stops only the task where it happens:

| Where the violation happens | What happens |
|---|---|
| in an HTTP handler | that request's task unwinds (running `defer` and `Drop`), the client gets `500 Internal Server Error`, the report is logged with a backtrace, and the server keeps serving other requests |
| in a task inside a `scope` | the other tasks of the scope are cancelled and the panic continues into the code around the scope |
| inside `isolate(…)` | the panic stops there and becomes an `err(TaskPanicked)` value (see below) |
| in `main`, outside any of these | the program prints the report and exits with code 101; in production the process supervisor restarts it |

**1. Check untrusted input before calling.** A contract on an `export` function is a promise the *caller* must keep. Code that receives input from outside (a request, a file, a message queue) checks it first and fails with a proper error. Contracts are ordinary predicates, so the caller can test the same one:

```tsootr fragment
fn withdraw_handler(req: Request) -> Response fails ApiError {
    val body = try req.json<WithdrawBody>();
    if !positive(body.cents) {
        fail .Invalid(reason: "amount must be positive");     // the client gets a 422, not a 500
    }
    mut account = try load_account(body.account_id);
    account.withdraw(body.cents) catch e {                 // `requires positive(…)` now always holds
        fail .Invalid(reason: "{e}");                       // InsufficientFunds is an expected error
    };
    Response.text(Status.Ok, "done")
}
```

For request bodies, `@validate(positive)` on a field does the same check automatically and turns a failure into a validation error ([08](08-errors.md#validation-errors)). If a client can still trigger a violation, the report blames the caller, and the caller's code is what needs fixing.

**2. Don't try to catch violations to keep going.** If you want to handle a condition, it is an expected situation: make it a `fails` error instead of a contract.

**3. Isolate independent jobs.** A request is already isolated by the HTTP server. For your own long-running loops, such as a queue worker, `isolate(fn() => …)` runs a closure in its own task scope and returns a `Result<T, TaskPanicked>`. A panic inside becomes `err(p)`, where `p.message` and `p.backtrace` describe it, so one broken job can't stop the worker:

```tsootr fragment
fn run_worker(queue: Queue) -> () fails QueueError with Net, Clock {
    loop {
        val job = try queue.next();
        match isolate(fn() => process(job)) {
            ok(()) => try queue.ack(job.id),
            err(p) => {
                log.error("job {job.id} crashed: {p.message}", ["backtrace": p.backtrace]);
                try queue.dead_letter(job.id);                  // keep it for inspection, don't retry a bug
            },
        }
    }
}
```

`isolate` catches panics only. If the closure fails with an error, `isolate` fails with that same error, so it still needs `try` or `catch` like any failing call.

**4. Expect no checks in production.** Release builds check no contract. What has to be refused in production, such as wrong input, is an error with `fails`, and never only a contract.

## Contracts and testing

- **Property tests** ([11](11-testing.md#property-based-tests)) use a function's `requires` to leave out invalid inputs and its `ensures` as the assertion. Only a call written in the test itself leaves an input out. When your code breaks a `requires` further down, that is a bug, and the test fails. A function with contracts gets a meaningful property test from one line:

  ```tsootr fragment
  test "transfer satisfies its contracts" for (from: Account, to: Account, m: Money) in any {
      mut a = from.copy();
      mut b = to.copy();
      transfer(&a, &b, m) catch {};   // `requires` leaves out inputs; `ensures` and invariants are checked
  }
  ```

- A `where` clause restricts generation explicitly: `for (n: Int) in any where positive(n)`.
- **Fuzzing** treats every contract violation as a finding.
- `tsootr test --contracts-coverage` reports clauses that were never exercised by any test.

## Contracts in tooling

*Planned.*

- `tsootr doc` shows the contracts of each function, as well as reusable contracts as their own items.
- LSP hover shows them, and `tsootr context <fn>` ([17](17-tooling-and-ai.md#language-server)) includes them, because they are the most valuable part of a signature to give a model.
- `tsootr query 'violates(positive)'` finds the call sites where a contract was violated in recent test runs.

## Open questions

1. **Error-path postconditions.** Proposal: `ensures err: self.balance == old(self.balance)`, meaning "on failure, nothing changed". This is useful for transactional code.
2. **Refinement-style parameters.** `fn withdraw(amount: Int where positive)` as sugar for `requires positive(amount)`. It reads well, but it blurs types and contracts.
3. **Static verification.** Contracts are pure and side-effect free by construction, so a future command, `tsootr verify`, can prove them with an automatic theorem prover. It is planned for after v1, and then replaces the checks at run time. A research sketch of what it would take is in [formal verification](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/formal-verification-research.md).
4. **Quantifiers.** `all`/`any` over collections already work through iterator methods (`xs.iter().all(fn(x) => positive(x))`). Should a dedicated `forall x in xs: positive(x)` syntax exist? Current choice: no.

## Design rationale

- **Why a dedicated `contract` declaration instead of plain `fn ... -> Bool`?** The keyword lets the compiler enforce purity and read-only parameters. It makes contracts removable without changing behaviour, gives violation reports clause-level detail, and lets tools (docs, property tests, `tsootr context`) treat contracts as specification rather than code.
- **Why `contract` and not `ct`?** Tsootr spells its keywords out (only `fn` is abbreviated). Each declaration is written once and read many times, and a full word is clear to every reader, human or model.
- **Why explicit arguments?** Binding parameters implicitly by name (`ensures has_funds` picking up a local `self`) breaks when someone renames a variable and hides data flow. Explicit calls are ordinary expressions that every tool already understands.
- **Prior art:** Eiffel (design by contract, blame), Ada 2012/SPARK (`Pre`/`Post`, `Type_Invariant`), Dafny (`predicate`, `old`, static verification), Racket (contract blame), D (`in`/`out`/`invariant`), Kotlin contracts.
