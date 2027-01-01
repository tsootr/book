# 6. Memory: values, borrows and ownership

Every value a program creates uses memory, and that memory must be released when the value is no longer needed, exactly once, and never while something still uses it. This chapter explains how Tsootr does that without any work from you and without a background collector: who owns each value, when it is copied, moved or lent to a function, and when it is freed. It is the chapter that most shapes how Tsootr code is written, so it is worth reading slowly.

The model is called **mutable value semantics**: every variable holds its own value, which you can change, and no other variable can see the change. Values that hold resources (memory, files, connections) release them automatically when their owner goes away ([RAII and `drop`](#raii-and-drop)). There are no addresses in the language, and you never have to say how long a borrowed value lives.

The whole model fits in five rules:

1. **Every variable owns its value.** Two variables never refer to the same mutable data.
2. **Functions borrow by default.** A parameter is a temporary read-only view of the caller's value. `mut` borrows it mutably, and `own` takes ownership.
3. **Borrows are second-class.** They exist only for the duration of a call or a block. You cannot store one in a struct, return one or capture one in a closure that escapes.
4. **The last use of a value moves it, and any other use that needs ownership must copy it explicitly** (`.copy()`). Plain types (numbers, `Bool`, small `@derive(Plain)` structs) and texts (`Str`) are copied implicitly.
5. **When the owner goes out of scope, the value is destroyed** in reverse declaration order. A `defer` statement in that scope takes its turn in the same order.

Shared ownership exists (`SharedPtr`, `SyncSharedPtr`), but you must ask for it explicitly, and shared data is read-only unless it sits behind a synchronisation type.


> The exact rules of this chapter are in the reference: [memory](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#memory). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Values all the way down

```tsootr
fn main() -> () {
    mut a = [1, 2, 3];
    mut b = a.copy();        // b is an independent value
    b.push(4);
    println("{a} {b}")
}
// Output: [1, 2, 3] [1, 2, 3, 4]
```

Assigning, passing or returning a value never creates an alias. Mutating `b` can never change `a`. This holds for every type, including `List`, `Map`, `Str` and user structs. Programs become easy to reason about locally: to understand a variable, you only read the code that names it.

> **Implementation note.** `Str`, `List`, `Map` and `Set` use copy-on-write buffers, so `.copy()` is O(1) and the real copy happens lazily on the first mutation. That is an optimisation, not a semantic difference: the observable behaviour is always "independent values".

## Moves: implicit on last use

When a value is used for the last time in a position that needs ownership (assignment, `own` parameter, return, struct field initialiser, captured by an escaping closure), the compiler **moves** it. A move costs nothing at runtime. The source variable simply stops being usable.

```tsootr
fn main() -> () {
    val names = ["ada", "grace"];
    val team = Team { names };        // last use of `names`: moved
    println("{team.names.len()} names")
}
// Output: 2 names
```

When the value is used again later, the compiler refuses to guess. It asks for an explicit copy:

```tsootr compile_fail E0302
fn main() -> () {
    val names = ["ada", "grace"];
    val team = Team { names };        // error[E0302]: `names` is used later (line 4)
    println("{names}")               //   help: write `names.copy()` to keep an independent copy
}
```

```tsootr
# val names = ["ada", "grace"];
    val team = Team { names: names.copy() };   // OK, cost is visible
```

A type that can't be copied, such as an open file, has no `.copy()` to suggest. There the compiler points at the later use instead: `error[E0301]: `file` was moved on line 3`.

### Only an owner can give a value away

A function that borrows a value can read it, but can't give it to someone else:

```tsootr compile_fail E0303
struct Member { name: Str, roles: List<Str> }

fn roles_of(m: Member) -> List<Str> {
    m.roles                      // error[E0303]: cannot move out of `m`: it is borrowed
}
```

Return a copy (`m.roles.copy()`), or take ownership with `own m: Member`. The same holds for the variable of a `for` loop, an element such as `xs[0]`, and a variable that a closure captured.

### Plain types

A type is **plain** if copying it is a trivial bit copy and it owns no resources. Plain values are copied implicitly, like integers in every language:

- All numeric types, `Bool`, `Char`, `Duration`, `Time`, and `()`.
- Tuples and fixed arrays of plain types, and `Option<T>` when `T` is plain.
- Structs and variants declared with `@derive(Plain)`, which requires every field to be plain. The compiler rejects `@derive(Plain)` on types larger than 64 bytes (lint `large-plain`), so implicit copies stay cheap.

```tsootr
@derive(Plain, Eq, Debug)
struct Point { x: Float, y: Float }

fn main() -> () {
    val p = Point { x: 1.0, y: 2.0 };
    val q = p;                // implicit copy, p still usable
    println("{p:?} {q:?}")
}
// Output: Point { x: 1.0, y: 2.0 } Point { x: 1.0, y: 2.0 }
```

### Texts

A `Str` owns memory, so it isn't plain, but it is copied implicitly all the same. Texts are passed around all the time, and a copy costs very little: both share the same buffer until one of them changes.

```tsootr
fn longer(a: Str, b: Str) -> Str { if a.len() > b.len() { a } else { b } }

fn main() -> () {
    val name = "Ada";
    mut loud = name;             // implicit copy, name still usable
    loud += "!";                 // `loud` gets a buffer of its own here
    println("{name} {loud} {longer(name, loud)}")
}
// Output: Ada Ada! Ada!
```

The same holds for an `Option<Str>` and for a tuple of texts and plain values. It doesn't hold for lists, maps, or your own structs that contain a `Str`: those need `.copy()`. A type that holds a `Str` isn't plain:

```tsootr compile_fail E0609
@derive(Plain)
struct City { name: Str, at: (Float, Float) }   // error[E0609]: `name: Str` is not plain
```

### Copy

`.copy()` comes from the `Copy` trait. The standard library implements it everywhere it makes sense, and `@derive(Copy)` implements it for user types. Types that represent unique resources (`File`, `Socket`, `Mutex`, `Task`) do **not** implement `Copy`, so they can only move.

`copy` is a **reserved method name**. Only `impl Copy for T` may define it, so `x.copy()` means "duplicate this value" in every program, and a type can't redefine it to mean something else ("copy this file to disk" is `copy_to`). See [method resolution](09-traits-and-generics.md#reserved-method-names).

## Parameter conventions

Every parameter has a passing *convention*. The default fits 90% of code.

| Convention | Syntax | Callee gets | Caller writes | Caller afterwards |
|---|---|---|---|---|
| **default** | `x: T` | read-only borrow | `f(x)` | unchanged, still usable |
| **mut** | `mut x: T` | exclusive mutable borrow | `f(&x)` | sees the mutations |
| **own** | `own x: T` | ownership | `f(x)` (moves on last use) or `f(x.copy())` | `x` is consumed |

```tsootr
fn total(prices: List<Float>) -> Float {          // default: borrow
    prices.sum()
}

fn apply_discount(mut prices: List<Float>, pct: Float) -> () {   // mut: mutate in place
    for mut p in prices { p *= 1.0 - pct }
}

fn archive(own prices: List<Float>) -> Archive with Clock {   // own: take ownership
    Archive { prices, at: Time.now_utc() }
}

fn main() -> () {
    mut prices = [10.0, 20.0];
    apply_discount(&prices, 0.1);
    println(total(prices));
    val a = archive(prices);        // last use: moved, not copied
}
// Output: 27.0
```

- A `mut` parameter is an exclusive borrow of the **caller's** variable, so only a `mut` variable (or another `mut`/`own` parameter) can be passed, with `&x`. Changes are visible to the caller after the call.
- An `own` parameter is a local variable that the callee owns. It can be mutated and reassigned freely, and it is dropped at the end of the function unless it is moved on (stored, returned, passed to another `own` parameter).

> **A common misreading.** `mut x: T` does **not** give the function its own changeable copy of the argument. It lets the function change the caller's variable itself, and the `&x` at the call site warns the reader. If the function needs its own copy to change freely, the parameter is `own x: T`, and the caller passes `x` (giving it away) or `x.copy()` (keeping the original).

`&x` at the call site is **not** an address. It is a visible marker meaning "this call may mutate `x`". Only `mut` variables and `mut`/`own` parameters can be passed with `&`. Readers and AI tools can see every mutation from the call site.

Methods use the same conventions on `self`:

```tsootr
impl Counter {
    fn get(self) -> Int { self.n }                // read
    fn incr(mut self) -> () { self.n += 1 }           // mutate; called as `c.incr()` on a `mut` variable
    fn finish(own self) -> Report { Report { count: self.n } }   // consume; `c` is unusable afterwards
}
```

The `&` marker is implied for the method receiver (`c.incr()`, not `(&c).incr()`). Calling a `mut self` method on a `val` binding or a default-convention parameter is a compile error.

### Return values

Functions always return **owned values**. A function cannot return a borrow, so a returned value can never dangle. The compiler uses return-value optimisation: the result is constructed directly in the caller's storage.

### Projections

Field access (`user.address.city`) and indexing (`list[i]`, `map[key]`) produce **projections**: in-place borrows of a part of a value. A projection is usable wherever a borrow is (read, `&` for mut, `for mut`), but like every borrow it cannot be stored. The entry of a map may be missing, so `map[key]` is a projection only where it is looked at, as in `if map[key] is some(v)` ([07](07-strings-and-collections.md#mapk-v)); elsewhere it is a copy.

```tsootr
mut users: List<User> = load();
users[0].name = "Ada";                 // in place, no copy
rename(&users[3].name, "Grace");       // mut projection
```

User types can define projections with `subscript`, which *yields* a borrow instead of returning a value:

```tsootr
# mut m = Matrix { data: List.filled(0.0, 9), cols: 3 };
impl Matrix {
    subscript(self, row: Int, col: Int) -> Float {
        yield self.data[row * self.cols + col]
    }
}

m[1, 2] = 3.0;       // uses the mut form of the subscript
```

A `subscript` can also lend what a pattern finds, such as the value inside an `Option`:

```tsootr
struct Slots { items: List<Option<Str>> }
impl Slots {
    subscript(self, id: Int) -> Str {
        match self.items[id] {
            some(name) => { yield name; }
            none => panic("slot {id} is empty"),
        }
    }
}

test "changing what is inside" {
    mut s = Slots { items: [some("a"), none] };
    s[0].push_str("b");
    expect_eq(s.items, [some("ab"), none]);
}
```

## The law of exclusivity

While a value is borrowed `mut`, **no other access to it** (read or write) may overlap that borrow. While it is borrowed read-only, it may not be mutated. The compiler checks this statically, and the checks are local to one function because borrows can't escape.

```tsootr compile_fail E0310
mut xs = [1, 2, 3];
for x in xs {
    xs.push(x)        // error[E0310]: cannot mutate `xs` while it is borrowed by the `for` loop (line 2)
}
```

```tsootr compile_fail E0311
# mut xs = [1, 2, 3];
fn swap_first_last(mut a: List<Int>, mut b: List<Int>) -> () {
    val first = a[0];
    a[0] = b[b.len() - 1];
    b[b.len() - 1] = first;
}

swap_first_last(&xs, &xs);   // error[E0311]: `xs` passed as `mut` twice in the same call
```

Exclusivity rules out iterator invalidation, aliasing bugs and (with [concurrency](13-concurrency.md)) data races, all with one rule and no annotations.

Disjoint fields count as separate values, so this is allowed:

```tsootr
# mut state = State { inbox: ["hi"], outbox: [] };
move_between(&state.inbox, &state.outbox);     // OK: different fields
```

Two different indices of the same list cannot be proven disjoint, so there is a method for exchanging them:

```tsootr fragment
xs.swap(i, j);
```

## Why there are no references in structs

A struct field can't hold a borrow. A borrow is temporary access to a value that belongs to someone else. If a struct could keep one, the struct might outlive the value it points into, and the compiler would need extra annotations on every such type and function to prove it doesn't. Tsootr forbids this instead, so it never asks for such annotations. The alternatives cover the real use cases:

| You want… | In Tsootr |
|---|---|
| A struct that reads a big input | Own it (`input: Str`): `Str` shares buffers copy-on-write, so `.copy()` is O(1) |
| A view into part of a string/list | Store indices (`Range`) or a cheap slice value (`input.slice(a..b)` returns an owned `Str` sharing the buffer) |
| A parent/child graph, a tree with back-links | `Arena<T>` + `Id<T>` handles (preferred) or `SharedPtr<T>` + `WeakPtr<T>` |
| Shared configuration read by many tasks | `SyncSharedPtr<Config>` |
| Shared mutable state between tasks | `SyncSharedPtr<Mutex<T>>`, `SyncSharedPtr<Atomic<Int>>`, or (often better) a channel |

## RAII and `drop`

A type that owns a resource implements the `Drop` *trait*: it provides a `drop` method that the compiler calls automatically when the value is destroyed. (`impl Drop for TempDir` reads "here is how `TempDir` implements `Drop`". Traits are explained in [09](09-traits-and-generics.md).)

```tsootr fragment
struct TempDir {
    path: Path,
}

impl Drop for TempDir with Fs {              // `drop` needs the file system
    fn drop(mut self) -> () {
        fs.remove_all(self.path) catch {}    // drop cannot fail; errors are swallowed or logged
    }
}

fn main() -> () {
    val dir = TempDir.create();
    use_dir(dir)
}   // dir.drop() runs here
```

Rules:

- `drop` runs exactly once, when the owner goes out of scope, unless the value was moved elsewhere (the new owner drops it).
- Locals are dropped in **reverse declaration order**. Struct fields are dropped in **declaration order** after the struct's own `drop` (if any). List elements are dropped front to back.
- `drop` must not fail (`-> ()` only) and should not block for long. Long cleanup belongs in an explicit `close()`-style method with a `fails` clause (`fn close(own self) -> () fails IoError`). `drop` is the safety net.
- Panics unwind the current task and run `drop` for everything in scope (see [Runtime](https://github.com/tsootr/lang/blob/main/docs/reference/L0109.md)).
- A trait's method doesn't mention the capabilities that one type needs, so the `impl` block does: `with Fs`. Creating a `TempDir` then needs `Fs`, and the value keeps it for its `drop` ([12](12-capabilities.md#capabilities-that-a-value-keeps)).
- You cannot call `drop` directly. To destroy a value early, use `discard(x)` (a function with an `own` parameter that does nothing), or end its scope.

## `defer`

`defer` schedules a statement or block to run when the enclosing scope exits, through normal completion, `return`, `break`, `fail`, `try` propagation or panic unwinding. The scope is undone from its end to its start: the last `defer` runs first, and each one runs **before** the locals declared above it are dropped, so it can still use them. Locals declared below it are already gone. The examples use `try`, which passes an error on to the caller, and `fails`, which declares the errors a function can return ([08](08-errors.md)).

```tsootr
fn handle(mut conn: Conn) -> () fails IoError with Clock, Log {
    val started = Time.now();
    defer log.info("request took {Time.now() - started}");

    try conn.write("hello");
    try conn.flush()
}
```

`errdefer` runs only when the scope exits through an error (`fail` or propagated `try`):

```tsootr
fn create_user(db: Db, u: NewUser) -> User fails DbError {
    val tx = try db.begin();
    errdefer tx.rollback();
    val user = try tx.insert(u);
    try tx.commit();
    user
}
```

Use `defer` for one-off cleanup. Use `Drop` when the cleanup belongs to a type.

## Shared ownership

### `SinglePtr<T>`: a single owner on the heap

`SinglePtr<T>` owns a heap-allocated `T`. You need it mainly for recursive types:

```tsootr
variant Expr {
    Num(Float),
    Add(SinglePtr<Expr>, SinglePtr<Expr>),
}
```

Where the value is only read, a `SinglePtr<T>` works like a `T`. A pattern looks into it, and a function that takes an `Expr` accepts a `SinglePtr<Expr>`:

```tsootr
fn eval(e: Expr) -> Float {
    match e {
        .Num(n) => n,
        .Add(a, b) => eval(a) + eval(b),   // `a` and `b` are `SinglePtr`s
    }
}

println(eval(.Add(SinglePtr.new(.Num(1.5)), SinglePtr.new(.Num(2.0)))));
// Output: 3.5
```

To give the value away, take it out of the pointer with `b.into_inner()`.

`SinglePtr` behaves like a value: `.copy()` deep-copies, and it is never shared.

### `SharedPtr<T>` and `SyncSharedPtr<T>`: shared, immutable

`SharedPtr<T>` (single task) and `SyncSharedPtr<T>` (any task, atomic counts) give **shared read-only** access to a heap value, which is read as directly as the value in a `SinglePtr`. Assigning or passing one increments a count, which is implicit as for a `Str`: what gets copied is the handle, not the data.

```tsootr
val config = SyncSharedPtr.new(load_config());
scope {                          // `scope` and `spawn` run work concurrently, see chapter 13
    for i in 0..4 {
        val cfg = config;        // shares, count + 1
        spawn worker(i, cfg)
    }
}
```

You cannot mutate through `SharedPtr`/`SyncSharedPtr`. That would let two owners observe each other's changes, which breaks rule 1. For shared mutation, wrap the value in a type that enforces exclusivity at run time:

| Type | Use |
|---|---|
| `SharedPtr<CheckedPtr<T>>` | single-task shared mutation. `checked.update(fn(mut v) => ...)` panics on re-entrant access |
| `SyncSharedPtr<Mutex<T>>` | multi-task shared mutation. `m.lock(fn(mut v) => ...)` |
| `SyncSharedPtr<RwLock<T>>` | many readers, few writers |
| `SyncSharedPtr<Atomic<Int>>` | counters, flags |

The closure-based API means a lock guard can never escape its critical section, so unlocking cannot be forgotten.

`shared.make_mut(fn(mut v) => …)` (on `SharedPtr` and `SyncSharedPtr`) gives copy-on-write access: the closure modifies the value in place when this is the only handle, and works on a fresh copy otherwise ([std/sync](https://github.com/tsootr/lang/blob/main/docs/std/sync.md#sharedptrt-and-syncsharedptrt)).

### `WeakPtr<T>`

`WeakPtr<T>` is a non-owning handle to a `SharedPtr` allocation, used to break cycles. `weak.get()` returns `Option<SharedPtr<T>>`. Cycles of strong `SharedPtr`s leak. The `tsootr test --leaks` mode (*planned*) reports them.

### Prefer arenas for graphs

```tsootr
# import std/collections.{Arena, Id};
struct Graph {
    nodes: Arena<Node>,
}

struct Node {
    name: Str,
    edges: List<Id<Node>>,      // handles, not references
}

mut g = Graph { nodes: Arena.new() };
val a = g.nodes.add(Node { name: "a", edges: [] });
val b = g.nodes.add(Node { name: "b", edges: [a] });
g.nodes[a].edges.push(b);       // cycle, no SharedPtr, no leak
```

`Id<T>` is plain (an index plus a generation). Indexing a removed node panics with a clear message, and `g.nodes.get(id)` returns `Option<Node>`.

## Zero-initialisation? No: definite initialisation

Tsootr has no implicit zero values (the previous draft had them). Every variable must be definitely assigned before use, and the compiler checks it:

```tsootr
# val healthy = true;
val status: Status;
if healthy { status = .Up } else { status = .Down }
println(status);       // OK: assigned on every path
// Output: Up
```

Struct fields can declare defaults (`done: Bool = false`), which the literal may omit.

## Allocation

- Locals, struct fields and plain values live inline (on the stack or inside their owner).
- `Str`, `List`, `Map`, `Set`, `SinglePtr`, `SharedPtr` and `SyncSharedPtr` allocate on the heap.
- The default allocator is a per-thread, size-class allocator tuned for request/response workloads (see [Runtime](https://github.com/tsootr/reference/blob/main/runtime.md#allocator)).
- There is no `new`/`delete`, no `malloc`/`free` and no pointer arithmetic.

## Design rationale

- **Why not a borrow checker?** First-class references are what force lifetime annotations, `'a` in signatures and the hard borrow-checker errors. Making borrows second-class keeps almost all of the performance (no copies when passing parameters, in-place mutation) while removing that whole category of complexity. This is the bet made by [Hylo](https://hylo-lang.org) and Swift's ownership model. Tsootr applies it to service code, which rarely needs long-lived references anyway.
- **Why not a GC?** A GC would make tail latency less predictable and memory use higher. RAII also gives deterministic cleanup of sockets, files, DB transactions and locks, which matters more in services than raw allocation speed.
- **Why implicit moves but explicit copies?** In the previous draft, copies were implicit and moves needed `move()`. That makes the *expensive* operation the silent one. Tsootr flips it: the silent operation is free, and the expensive one has a name you can see and grep for.
- **Why there are no references in structs.** Languages that allow them (for example Rust, with `struct Parser<'a> { input: &'a str }`) need *lifetime annotations* (`'a`) to check them. Removing that one feature removes the need for lifetimes altogether.
- **Why `mut` and `own`?** The names say what the function gets. `mut` matches `mut` variables: only something mutable can be lent mutably. `own` holds even when the caller passes a copy (`f(x.copy())`), where a word like `move` would not. Mojo made the same move away from `inout` in 2024 (`inout` → `mut`, `borrowed` → `read`). Hylo calls these conventions `inout` and `sink`. Readers who know Rust should note that its `fn f(mut x: T)` is Tsootr's `own x: T`, while Tsootr's `mut x: T` is closer to Rust's `x: &mut T`.
- **Why `&x` at call sites?** It makes mutation visible in code review and to AI assistants, who otherwise have to look up every callee's signature.
- **Why `.copy()` and not a sigil such as `~x`?** `&x` marks something that would otherwise be invisible: the callee changes your variable. A copy is already visible as `.copy()`, a reserved method of `Copy` that also works in generic code and can be searched for. Most copies aren't call arguments anyway (struct fields, `val b = a.copy()`, map inserts, return values), so a call-site sigil would add a second spelling without replacing the first. `~` also already names the current package in import paths, and a one-character sigil is easy to miss in review.

- **Why are texts copied implicitly?** Three programs written to try these rules called `.copy()` 56 times, 39 of them on a text or an `Option` of one, and none of the errors before that pointed at a mistake ([trial of the memory model](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/memory-model-trial.md)). Lists and maps stay explicit, although their copies share a buffer too, because programs change them in place far more often, and that is when the real copy happens.

> **Open question:** should `own` parameters accept non-last-use arguments with an implicit copy plus a warning, instead of a hard error? Current choice: hard error, with a fix-it that inserts `.copy()`.
