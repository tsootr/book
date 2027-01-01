# 4. Functions

A function gives a name to a piece of work, so it can be reused, tested and understood on its own. In Tsootr a function's signature tells you everything a caller needs: what it takes, what it returns, how it can fail and which side effects it has. This chapter shows how to declare and call functions, how arguments are passed, named and given defaults, how to write *closures* (functions without a name, written inside an expression), and how a parameter can take a value known at compile time.


> The exact rules of this chapter are in the reference: [functions](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#functions). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Declaration

```tsootr
fn add(a: Int, b: Int) -> Int {
    a + b                     // last expression is the return value
}

fn log_line(msg: Str) -> () with Stdio, Clock {    // returns (); prints and reads the clock
    println("[{Time.now()}] {msg}")
}
```

- Every parameter type and the return type are **always written out**. Inference stops at function boundaries, so a signature is a complete contract that readers, reviewers and AI tools can trust without reading the body.
- The return type is **mandatory**, `-> ()` included. There is one form for every function, and a reader never has to infer what "no arrow" means.
- The full signature is the return type followed by optional clauses, always in this order (the formatter enforces it, with one clause per line when the signature is multi-line):

| Clause | Says | Chapter |
|---|---|---|
| `-> T` | what the function returns on success | — |
| `fails E1, E2` | which errors it can fail with | [08](08-errors.md#failing-functions-fails) |
| `with C1, C2` | which capabilities (side effects) it uses | [12](12-capabilities.md) |
| `where …` | generic constraints | [09](09-traits-and-generics.md) |
| `requires …` / `ensures …` | contracts | [16](16-contracts.md) |

```tsootr
fn transfer(mut from: Account, mut to: Account, amount: Money) -> ()
    fails    TransferError
    with     Log
    requires valid_transfer(from, to, amount)
    ensures  from.balance + to.balance == old(from.balance + to.balance)
{
    if amount.cents > from.balance { fail .Insufficient; }
    from.balance -= amount.cents;
    to.balance += amount.cents;
    log.info("moved {amount.cents} cents")
}
```

- A body that is a single expression can be written `=> expr;` instead of `{ expr }`, the same arrow as short closures:

```tsootr
fn square(x: Int) -> Int => x * x;
```

## Parameter conventions

These are explained in depth in [06 — Memory](06-memory.md#parameter-conventions).

```tsootr fragment
fn length(s: Str) -> Int;                  // borrow (default)
fn normalize(mut s: Str) -> ();                // exclusive mutable borrow, call: normalize(&s)
fn store(own s: Str) -> ();                     // takes ownership, call: store(s)
```

Inside the function, a default-convention parameter is read-only: it can't be reassigned or mutated. `mut` parameters can be mutated, and the caller sees the changes. `own` parameters are owned local values and can be mutated freely:

```tsootr
fn normalized(own path: Str) -> Str {
    path = path.trim();                    // OK: `path` is owned
    if !path.starts_with("/") { path = "/" + path }
    path
}
```

The `&` shows, at the call, which arguments the function may change. It is required for a `mut` parameter and an error for any other:

```tsootr compile_fail E0211
fn double(mut n: Int) -> () { n *= 2; }

fn main() -> () {
    mut count = 4;
    double(count);        // error[E0211]: parameter `n` is `mut`: its argument is written with `&`
    println("{count}");
}
```

## Named and default arguments

Any argument can be passed by name. Parameters with defaults can be omitted.

```tsootr fragment
fn format_price(amount: Float, currency: Str = "EUR", decimals: Int = 2, symbol: Bool = true) -> Str;

val a = format_price(9.5);                                  // "€9.50"
val b = format_price(9.5, currency: "USD");                 // "$9.50"
val c = format_price(amount: 9.5, decimals: 0, symbol: false);   // "10 EUR"
```

Rules:

- Positional arguments come first, named arguments after them, in any order. After a named one, `symbol` is short for `symbol: symbol`.
- **`true`, `false` and numbers should be named in calls of functions with more than 2 parameters**, except a number that comes first. The `unnamed-literal-arg` lint is on by default: `format_price(9.5, "USD", 0, false)` warns and suggests `decimals: 0, symbol: false`.
- Default values are evaluated at each call, in the caller's context.
- A method of a trait has its default values in the trait. An `impl` of the trait can't give others ([09](09-traits-and-generics.md)).
- There is **no overloading**. One name means one function. Defaults and variants cover the usual reasons for overloading.

## Compile-time parameters

A parameter marked `comptime` takes a value that must be known during compilation: a literal, a module-level `val`, another `comptime` parameter, or a `comptime` expression ([15](15-metaprogramming.md#comptime-evaluation)). Inside the function it is a constant, so it can be used where only constants are allowed: an array length, a vector shuffle pattern, a tile shape, or an `if comptime` test.

```tsootr
# val packet = "0123456789abcdef0123456789abcdef".to_bytes();
/// Splits `data` into blocks of `size` bytes and XORs them together.
fn fold_blocks(data: Bytes, comptime size: Int) -> [Byte; size] {
    mut acc: [Byte; size] = [0; size];
    for block in data.chunks_exact(size) {
        for i in 0..size { acc[i] = acc[i] ^ block[i]; }
    }
    acc
}

val a = fold_blocks(packet, 16);          // a copy of the function with size = 16
```

The argument must be a constant. A value that is only known when the program runs is rejected:

```tsootr compile_fail E0410
fn checksum(packet: Bytes, n: Int) -> () {
    val b = fold_blocks(packet, n);       // error[E0410]: `n` is not known at compile time
}
```

- The compiler builds one copy of the function for each distinct value used, like a generic function for each type ([09](09-traits-and-generics.md#monomorphisation)).
- A `comptime` parameter has the type `Int`, `Bool`, a data-free variant, or a fixed-size array of those (`[Int; 4]`). It uses the default convention: `comptime` can't be combined with `mut` or `own`.
- GPU kernels use them for tile and group sizes ([19](19-gpu-programming.md#kernels)), and `std/simd` for shuffle patterns ([simd](https://github.com/tsootr/lang/blob/main/docs/std/simd.md#reductions-and-rearranging)).
- A requirement on the value is checked during compilation with `comptime assert(SIZE > 0, "SIZE must be positive")` at the start of the body: a call with a wrong value is a compile error at the call.

## Generic functions

A *generic* function works for many types. `<T: Ord>` declares a type parameter `T`, which stands for any type that can be ordered (compared with `<`, `>=`, …). Traits like `Ord` and the full rules are in [09](09-traits-and-generics.md).

```tsootr
fn max<T: Ord>(own a: T, own b: T) -> T {
    if a >= b { a } else { b }
}

val m = max(3, 7);            // T inferred as Int
println(m);
// Output: 7
```

Explicit type arguments are rarely needed, and the values must still match them:

```tsootr compile_fail E0201
val f = max<Float>(1.0, 2);   // error[E0201]: expected `Float`, found an integer literal
```

See [09 — Traits & generics](09-traits-and-generics.md).

## Methods

Methods are functions declared in an `impl` block. Their first parameter is `self`, with a convention:

```tsootr
struct Account { balance: Int }

impl Account {
    fn new() -> Account => Account { balance: 0 };     // associated function (no self)

    fn balance(self) -> Int => self.balance;            // read
    fn deposit(mut self, amount: Int) -> () {             // mutate
        self.balance += amount
    }
    fn close(own self) -> Int => self.balance;         // consume
}

mut acc = Account.new();
acc.deposit(100);
val final_balance = acc.close();     // acc is no longer usable
```

The *uniform call syntax* is deliberately **not** supported: `deposit(&acc, 100)` does not work for methods. There is one way to call a method.

## Closures

A function value (a closure, or lambda) is written like a function declaration without the name. It uses the same `fn` keyword as declarations and as function types:

```tsootr
# val users = sample_users();
# val orders = sample_orders();
# val s = "8080";
# mut total = 0;
// Full form: exactly a declaration minus the name, every type written
val greet = fn(name: Str) -> () {
    val msg = "hello {name}";
    println(msg);
};

// Short form: `=>` and an expression, types inferred from the context
val active = users.filter(fn(u) => u.active);
val double = fn(x: Int) => x * 2;                 // parameter types are optional, not forbidden
orders.iter().for_each(fn(o) => { audit(o); total += o.amount; });   // the expression may be a block
val ready  = Result.of(fn() => parse_port(s));    // no parameters
```

| Form | Syntax | Types |
|---|---|---|
| Full | `fn(p: T, …) -> R fails E { … }` | all written, like a declaration (`fails` optional) |
| Short | `fn(p, …) => expr` | parameter types optional, return type and error set inferred |

- `->` always introduces a written return type, and `=>` a single-expression body, in declarations and closures alike. Only closures may leave the types out. In `(u) -> u.active` a parser couldn't tell whether `u.active` is a type or the body, which is why the short form has its own arrow.
- Parameter conventions work as in declarations: `fn(mut v) => v += 1`, `fn(own job) => run(job)`. When the closure is passed to a function type that says `own`, the word may be left out. A closure that changes its argument always writes `mut`; one that only reads leaves it out, even where the function type says `mut`.
- A parameter can take a value apart, like `val` does: `pairs.map(fn((name, age)) => "{name}: {age}")`.
- In expression position, `fn(` or `fn[` starts a closure, and `fn name` starts a nested declaration. The parser never needs to look ahead.
- A closure has no `with` clause: it captures the capabilities available where it is created ([12](12-capabilities.md)).

Function types are written `fn(Int) -> Int`, again with the return type always present. They can carry conventions and a `fails` clause: `fn(mut List<Int>) -> ()`, `fn(Str) -> Int fails ParseError`.

### Capture

Closures capture variables from their environment. **How** they capture depends on whether the closure escapes:

| Closure kind | Captures | Example |
|---|---|---|
| **Non-escaping** (passed directly as an argument and not stored by the callee) | borrows (read or exclusive, inferred) | `list.map(fn(x) => x + offset)` |
| **Escaping** (stored, returned, sent to a task) | copies plain values and texts, **moves** others (last use) or requires explicit `.copy()` | `router.get("/", fn(req) => handler(req, db))` |

A parameter of function type is non-escaping by default. A callee that wants to store it declares it with `own`:

```tsootr fragment
fn on_event(mut self, own callback: fn(Event) -> ()) -> ();      // escaping
fn each(self, f: fn(Item) -> ()) -> ();                             // non-escaping: can borrow freely
```

Because non-escaping closures can borrow mutably, the usual higher-order code needs no workarounds:

```tsootr
# val orders = sample_orders();
mut total = 0;
orders.iter().for_each(fn(o) => total += o.amount);     // exclusive borrow of `total` for the call
println(total);
// Output: 30
```

Inside a non-escaping closure, assigning to a variable of the enclosing function mutates it, so that variable must be `mut` (see [02 — scoping rules](02-basics.md#scoping-rules)). Variables declared inside the closure are local to it. An escaping closure can't mutate the enclosing function's variables.

A chain of iterators runs the closures of `filter` and `map` later, but still inside the same expression. So they can read the variables around them, and can't change them ([closures in a chain](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#functions--closures-in-a-chain)):

```tsootr
val temperatures = [14, 17, 15, 19];
val warmer = (1..temperatures.len()).filter(fn(i) => temperatures[i] > temperatures[i - 1]).count();
println(warmer);
// Output: 2
```

An escaping closure that captures by move owns its captures. A closure value is `Copy` only if all its captures are, and `Send` only if all its captures are. A closure that isn't `Send`, such as one that captured a `SharedPtr`, can be called and passed to functions like `map`, but not stored or returned ([13](13-concurrency.md#functions-and-tasks)).

### Capture lists (optional)

When the inferred capture isn't what you want, write an explicit capture list between `fn` and the parameters:

```tsootr fragment
val handler = fn[db = db.copy(), log](req) => process(req, db, log);
```

## Recursion and tail calls

A function may call itself. Each call needs some memory until it returns, so a program that nests a million calls runs out of it.

`@tailrec` avoids this. When the call is the last thing the function does, nothing of the function is needed any more, and the compiler turns the call into a jump back to the start:

```tsootr
@tailrec
fn sum_to(n: Int, total: Int) -> Int {
    if n == 0 { return total; }
    sum_to(n - 1, total + n)
}

test "a million steps" {
    expect(sum_to(1_000_000, 0) == 500_000_500_000);
}
```

If something is left to do after the call, as in `n + sum_to(n - 1)`, the compiler says so instead of making an ordinary call. The exact conditions are in the [reference](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#functions--recursion).

## Variadics

There are no variadic functions. Pass a list: `sum([1, 2, 3])`. `println` and the formatting functions use interpolated strings instead of format arguments.

## Function contracts

Functions can declare preconditions (`requires`) and postconditions (`ensures`). A clause is an inline `Bool` expression or a call to a reusable, named **`contract`**. See [16 — Contracts](16-contracts.md) for the full rules.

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

`InsufficientFunds` is an error struct that carries the missing amount. See [designing error types](08-errors.md#designing-error-types).

## Effects in signatures

A function that performs side effects declares the capabilities it needs with `with` (see [12](12-capabilities.md)):

```tsootr fragment
fn fetch_rate(currency: Str) -> Float fails HttpError with Net, Clock;
```

## Design rationale

- **Fully annotated signatures**: local inference keeps code short, and annotated signatures keep it understandable on its own. Both matter more when part of the code is written by AI and has to be reviewed by humans.
- **Named arguments instead of overloading/builders**: `format_price(9.5, symbol: false)` is readable without a builder type.
- **Closures use `fn`, like everything else that is a function.** A declaration, a function type and a function value share one keyword: `fn name(x: Int) -> Int { … }`, `fn(Int) -> Int` and `fn(x: Int) -> Int { … }`. There is one syntax to learn instead of two (Rust's `|x|`, Swift's `{ x in }`), every function value is found by searching for `fn(`, and nothing needs lookahead to parse. The short `=>` form (as in C#, JavaScript, PHP's `fn() =>`) keeps call sites almost as short as `|x|`. The same `=>` introduces a single-expression body everywhere: `fn square(x: Int) -> Int => x * x;` in a declaration, `fn(x) => x * x` in a closure. Only the closure may leave out the types.
- **Escaping vs non-escaping closures** (from Swift): non-escaping closures are by far the most common kind, and with the distinction they can borrow freely without any lifetime machinery.
