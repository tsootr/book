# 9. Traits and generics

Different types often share an ability: a user and an order can both be printed, compared or turned into JSON. A *trait* names such an ability, as a set of methods, and each type says how it provides them. *Generics* then let you write one function that works for every type with a given ability, instead of one copy per type. This chapter shows how to declare and implement traits, how to write and constrain generic functions and types, how to use a trait as a type, so that the implementation is chosen at run time, and which standard traits every type can have.


> The exact rules of this chapter are in the reference: [types](https://github.com/tsootr/lang/blob/main/docs/reference/traits.md). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Traits

A trait is a named set of methods that a type can implement.

```tsootr
# import std/math;
trait Shape {
    fn area(self) -> Float;
    fn name(self) -> Str => "shape";          // default implementation
}

struct Circle { r: Float }
struct Square { side: Float }

impl Shape for Circle {
    fn area(self) -> Float => math.PI * self.r * self.r;
    fn name(self) -> Str => "circle";
}

impl Shape for Square {
    fn area(self) -> Float => self.side * self.side;
}
```

- Implementation is **explicit** (`impl Trait for Type`). A type implements a trait only when you write that `impl`. Having methods with the right names isn't enough, so a type never implements a trait by accident.
- Traits may declare associated types and constants:

```tsootr fragment
trait Iterator {
    type Item;
    fn next(mut self) -> Option<Self.Item>;
}
```

  A constant without a value is given by each `impl`. One with a value can be left out:

```tsootr
trait Plan {
    val NAME: Str;
    val MAX_USERS: Int = 5;
}

struct Free {}
struct Team {}

impl Plan for Free {
    val NAME: Str = "free";
}

impl Plan for Team {
    val NAME: Str = "team";
    val MAX_USERS: Int = 50;
}

fn describe<P: Plan>(plan: P) -> Str => "{P.NAME}: up to {P.MAX_USERS} users";

fn main() -> () {
    println(describe(Free {}));
    println(describe(Team {}));
    println("{Team.MAX_USERS}");
}
// Output:
// free: up to 5 users
// team: up to 50 users
// 50
```

- A trait can require other traits: `trait Entity: Eq + Hash + Show { fn id(self) -> Str }`.
- Traits contain only methods, associated types, constants and [contracts](16-contracts.md). Traits have no fields.
- `requires`/`ensures` clauses on a trait method bind **every** implementation. An impl may add `ensures` clauses but not `requires` clauses (see [16](16-contracts.md#contracts-on-trait-methods)).

## Generics

Type parameters go in angle brackets and are constrained by traits:

```tsootr
fn largest<T: Ord + Copy>(items: List<T>) -> Option<T> {
    mut best: Option<T> = none;
    for x in items {
        val is_larger = match best { some(b) => x > b, none => true };
        if is_larger { best = x.copy() }
    }
    best
}

struct Page<T> {
    items: List<T>,
    next_cursor: Option<Str>,
}

impl<T: Show> Show for Page<T> {
    fn show(self) -> Str => "Page({self.items.len()} items)";
}
```

Several bounds, and `where` clauses for long ones:

```tsootr
fn index_by<T, K>(items: List<T>, key: fn(T) -> K) -> Map<K, T>
    where T: Copy, K: Hash + Eq
{
    mut out: Map<K, T> = [:];
    for x in items { out[key(x)] = x.copy(); }
    out
}
```

A bound may also say what an associated type of its trait is. This function takes any iterator, as long as its values are `Int`:

```tsootr
fn sum_of_squares<I: Iterator<Item = Int>>(own numbers: I) -> Int {
    mut sum = 0;
    for n in own numbers { sum += n * n; }
    sum
}

println(sum_of_squares([1, 2, 3].iter()));
println(sum_of_squares(1..4));
// Output:
// 14
// 14
```

### Monomorphisation

Generic code is **monomorphised**: the compiler generates specialised code for each set of type arguments, which gives zero-cost abstraction. To limit binary size and compile time:

- identical instantiations are shared across the whole build;
- debug builds may compile generics as one shared copy that receives the trait methods at run time (slower code, faster compilation) (opt-in, `tsootr build --fast-generics`).

### Length parameters

A generic can take a **length** as well as types: `comptime N: Int` declares one. It is inferred from the arguments like a type parameter, and it can be used as the length of a fixed-size array, as the length argument of another generic (`Simd<T, N>`, `Mask<N>`, [simd](https://github.com/tsootr/lang/blob/main/docs/std/simd.md)) and as a constant in the body.

```tsootr
/// The sum of every element of a fixed-size array of any length.
fn total<comptime N: Int>(xs: [Int; N]) -> Int {
    mut sum = 0;
    for i in 0..N { sum += xs[i]; }          // no bounds check: `i < N` (chapter 18)
    sum
}

/// A ring buffer of at most N values, stored inline without a heap allocation.
struct Ring<T, comptime N: Int> {
    items: [Option<T>; N],
    head: Int,
}

val t = total([1, 2, 3]);                     // N = 3
println(t);
// Output: 6
```

In a type, the length is written like the other type arguments: `Ring<Str, 8>` holds at most 8 strings. It can also be the name of a constant declared outside of any function:

```tsootr
struct Row<T, comptime N: Int> { cells: [T; N] }

val WIDTH: Int = 3;

fn sum(row: Row<Int, WIDTH>) -> Int => row.cells[0] + row.cells[1] + row.cells[2];

fn main() -> () { println(sum(Row { cells: [1, 2, 3] })); }
// Output: 6
```

`Row<Int, 3>` and `Row<Int, 4>` are different types, so a row of another width can't be passed to `sum`.

- A length parameter is always an `Int`; no other value can be a type parameter.
- Types can't compute with it: `[T; N * 2]` is not a type. A function that changes a length takes the result length as its own parameter (`fn widen<comptime M: Int>(…) -> [T; M]`) and checks the relation with `comptime assert(M == N * 2, "…")`, which fails at compile time at the instantiation that breaks it.
- Each length used compiles a separate copy, like each type ([monomorphisation](#monomorphisation)).

### What generics deliberately do not have

Generics are intentionally limited to "a type (or a few types) that satisfies some traits". In particular:

- A type parameter can't itself take parameters: you can write a function over any `List<T>`, but not one over "any container `C<T>`".
- There is no *specialisation*: a generic function has one body for every type, so behaviour never changes silently for one particular type.
- A generic can't take a variable number of type parameters.
- Values can't be type parameters, except lengths: a `comptime N: Int` parameter, used for the length of `[T; N]` and of the vector types ([length parameters](#length-parameters)).

These features make generic code much harder to read and to debug, and service code doesn't need them.

## Traits as types

The name of a trait is also a type: a `Shape` is a value of any type that implements `Shape`. Use it for a collection that mixes types, or for a part of a program that is chosen while it runs. Such a value is owned and stored on the heap. Which implementation of each method to call is decided at run time, through a small table of functions stored with the value (a *vtable*):

```tsootr
val shapes: List<Shape> = [Circle { r: 1.0 }, Square { side: 2.0 }];
for s in shapes {
    println("{s.name()}: {s.area():.2}")
}
// Output:
// circle: 3.14
// shape: 4.00
```

- A `T: Shape` value converts to `Shape` implicitly. This is the only implicit conversion in the language, and it happens only at an explicitly typed position. Without the type, `[Circle { r: 1.0 }, Square { side: 2.0 }]` is an error: a list has one type of items, and only you can say that it is `Shape`.
- The type decides, not the values: a `List<Shape>` that holds only circles still chooses each method at run time. A `List<Circle>` doesn't, and it isn't a `List<Shape>`.
- A variable passed to a `mut s: Shape` parameter must itself be declared as `Shape`: `mut s: Shape = Circle { r: 1.0 };`, then `grow(&s)`. The function may replace the value with another kind of shape, which a variable of type `Circle` couldn't hold.
- A `Shape` is a value like any other: moving it moves the pointer, and `.copy()` works if the trait requires `Copy`.
- `A + B` combines traits: `val x: Shape + Show = …` has the methods of both.
- For a trait with an associated type, write what the type is: `Iterator<Item = Int>` is any iterator over `Int`.
- Every trait can be used as a type. Methods with type parameters, or with `Self` in an argument position, are **unavailable** on such a value, and the compiler says so at the call. If such a method has no default body, the trait type can't be used for a type parameter with that bound.
- Two values of type `Shape` can have different types, so they can't be compared with `==` or `<`. To compare values of one type, use a type parameter:

```tsootr compile_fail E0604
fn larger(a: Ord, b: Ord) -> Bool => a > b;   // error[E0604]: the type `Ord` doesn't implement the trait `Ord`
```

```tsootr
fn larger<T: Ord>(a: T, b: T) -> Bool => a > b;

println(larger(3, 2));
// Output: true
```

- An `impl` block is for a struct or an enum, not for a trait. To give a trait to every type that implements `Shape`, write `impl<T: Shape> Named for T`.

A bound and a trait type look similar and cost differently. `fn f<T: Shape>(s: T)` is compiled once for each type it is called with. `fn f(s: Shape)` is compiled once, and each method call goes through the table. Storing a value as a `Shape` also allocates.

| Use | When |
|---|---|
| `fn f<T: Shape>(s: T)` | default: fastest, inlined |
| `fn f(s: Shape)` | mixed types, plugins, smaller binaries |

## Method resolution

A call `x.name(args)` is resolved at compile time, in this order:

1. **Inherent methods**, the ones in an `impl T { … }` block, are found first.
2. **Trait methods** come next, from traits that `T` implements and that are in scope: declared in the module, imported by name or with their module (`import std/term;`), or from the prelude.
3. If **two or more traits** in scope provide `name` for `T` and no inherent method does, the call is a compile error that lists every candidate. Disambiguate by calling the method through its trait:

```tsootr
trait Named { fn name(self) -> Str; }

impl Named for Circle { fn name(self) -> Str => "my circle"; }

val c = Circle { r: 1.0 };
println(Named.name(c));       // explicit trait
println(Shape.name(c));
println(c.area() > 3.0);      // only `Shape` has `area`: no ambiguity
// Output:
// my circle
// circle
// true
```

`Circle` now has two methods called `name`, one from each trait, so the short call is rejected:

```tsootr compile_fail E0601
val c = Circle { r: 1.0 };
println(c.name());   // error[E0601]: `name` is ambiguous: `Named.name` and `Shape.name` both apply
```

**Adding an import never silently changes a call.** If importing a trait would make an existing call resolve to a different method, the call becomes ambiguous and the compiler reports it (`E0601`). Code never changes behaviour without an error.

**A type can implement one trait several times**, with different type arguments. The types around a call choose the implementation. When they don't say enough, the call is ambiguous too, and you write the type argument:

```tsootr
trait Convert<T> { fn convert(self) -> T; }

struct Weight { grams: Int }

impl Convert<Int> for Weight { fn convert(self) -> Int => self.grams; }
impl Convert<Str> for Weight { fn convert(self) -> Str => "{self.grams} grams"; }

val w = Weight { grams: 250 };
val text: Str = w.convert();        // the type of `text` chooses
println(text);
println(Convert<Int>.convert(w));   // `w.convert()` would be ambiguous here
// Output:
// 250 grams
// 250
```

When an inherent method shadows a trait method of the same name, the `shadowed-trait-method` lint warns, and the trait version stays reachable as `Trait.name(x)`.

### Reserved method names

Two method names carry meaning that the memory model depends on, so they can only be defined by their trait:

| Name | Only defined in | Why |
|---|---|---|
| `copy` | `impl Copy for T` | `x.copy()` must always mean "duplicate this value". It is how copies are visible in code, what the compiler suggests after a move, and what tools search for ([06](06-memory.md#copy)). |
| `drop` | `impl Drop for T` | runs automatically at end of scope and can never be called directly ([06](06-memory.md#raii-and-drop)) |

```tsootr compile_fail E0602
# import std/io.{IoError};
# struct Document {}
impl Document {
    fn copy(self, to: Path) -> () fails IoError {}
}
```

```
error[E0602]: `copy` is reserved for the `Copy` trait
  --> src/doc.tsr:2:8
   |
 2 |     fn copy(self, to: Path) -> () fails IoError { ... }
   |        ^^^^ `x.copy()` must always mean "duplicate this value"
   = help: rename it, e.g. `copy_to`
```

The reservation applies only to **methods**. Variables, parameters, free functions and module functions may use these names: `fs.copy(from, to)` is fine, because it is a function in the `fs` module and not a method on a value. Traits other than `Copy` and `Drop` can't declare a method called `copy` or `drop` either.

## Coherence

Each pair `(Trait, Type)` has at most one implementation in a whole program. **Orphan rule:** you can write `impl Trait for Type` only in the module that defines `Trait` or the one that defines `Type`. To adapt a foreign type to a foreign trait, wrap it in a newtype.

## Standard traits

Each trait has a complete, commented example in [`examples/traits/`](https://github.com/tsootr/examples/blob/main/README.md#standard-traits). The methods each trait requires are listed in [built-in types](https://github.com/tsootr/lang/blob/main/docs/reference/built-in-types.md#core-traits).

| Trait | Purpose | Derivable | Example |
|---|---|---|---|
| `Eq`, `Ord`, `Hash` | comparison, ordering, hashing | yes | [eq.tsr](https://github.com/tsootr/examples/blob/main/traits/eq.tsr), [ord.tsr](https://github.com/tsootr/examples/blob/main/traits/ord.tsr), [hash.tsr](https://github.com/tsootr/examples/blob/main/traits/hash.tsr) |
| `Show` | user-facing text (`"{x}"`) | only for enums without data | [show.tsr](https://github.com/tsootr/examples/blob/main/traits/show.tsr) |
| `Debug` | developer text (`"{x:?}"`) | yes | [debug.tsr](https://github.com/tsootr/examples/blob/main/traits/debug.tsr) |
| `Copy` | explicit `.copy()` | yes | [copy.tsr](https://github.com/tsootr/examples/blob/main/traits/copy.tsr) |
| `Plain` | implicit bitwise copies (marker) | yes | [plain.tsr](https://github.com/tsootr/examples/blob/main/traits/plain.tsr) |
| `Default` | `T.default()` | yes | [default.tsr](https://github.com/tsootr/examples/blob/main/traits/default.tsr) |
| `Drop` | destructor | no | [drop.tsr](https://github.com/tsootr/examples/blob/main/traits/drop.tsr) |
| `Send` | may cross into another task (auto-implemented) | auto | [send.tsr](https://github.com/tsootr/examples/blob/main/traits/send.tsr) |
| `Error` | an error type: `Show` + optional `source()` | yes | [error.tsr](https://github.com/tsootr/examples/blob/main/traits/error.tsr) |
| `Iterator`, `Iterable` | `for` loops, iterator adapters | no | [iterator.tsr](https://github.com/tsootr/examples/blob/main/traits/iterator.tsr) |
| `From<T>` / `TryFrom<T>` | conversions: `Target.from(x)` | no | [from.tsr](https://github.com/tsootr/examples/blob/main/traits/from.tsr) |
| `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg` | arithmetic operators | no | [operators.tsr](https://github.com/tsootr/examples/blob/main/traits/operators.tsr) |
| `Index` | `x[i]` read access (use `subscript` for projections) | no | [index.tsr](https://github.com/tsootr/examples/blob/main/traits/index.tsr) |
| `Contains<T>` | the `x in value` test | no | [contains.tsr](https://github.com/tsootr/examples/blob/main/traits/contains.tsr) |
| `Data`, `Xml`, `Row`, … | serialisation (std library derives) | yes | [data.tsr](https://github.com/tsootr/examples/blob/main/traits/data.tsr) |

### Operator traits

Operators can be implemented **only** through the fixed operator traits above, which suits numeric types (`Money`, `Vec2`, `Decimal`). There are no custom operator symbols, and `==` always means `Eq`.

```tsootr
# @derive(Plain, Eq, Show, Debug)
# enum Currency { Eur, Usd }
@derive(Plain, Eq, Debug)
struct Money { cents: Int, currency: Currency }

impl Add for Money {
    fn add(self, other: Money) -> Money {
        assert(self.currency == other.currency, "currency mismatch");
        Money { cents: self.cents + other.cents, currency: self.currency }
    }
}
```

## Derive

`@derive(Eq, Hash, …)`, introduced in [05](05-structs-and-enums.md#attributes-and-derive), generates an `impl` of each listed trait. `@derive(Eq)` on `Product` is the same as writing `impl Eq for Product { … }` with a body that compares every field. A derived impl behaves exactly like a hand-written one. You can't have both for the same trait. If the generated behaviour isn't what you want, remove that trait from `@derive` and write the `impl` yourself. Library authors can write their own derives with `comptime` code ([15](15-metaprogramming.md#derives)).

## Extension through traits

Tsootr has no extension methods on foreign types. To add behaviour, define a trait in your module and implement it for the foreign type (the orphan rule allows this, because you own the trait), then import the trait where you use it:

```tsootr
trait Slugify { fn slugify(self) -> Str; }
impl Slugify for Str { fn slugify(self) -> Str => self.to_lower().replace(" ", "-"); }

println("Hello World".slugify());
// Output: hello-world
```

## Design rationale

- **Angle brackets for generics** (`List<Int>`, as in C++, Rust, Java, C#, TypeScript, Swift and Kotlin) are what most developers, and most of the code LLMs learned from, expect. Square brackets were considered (as in Go, Scala and Mojo) but rejected: Tsootr already uses `[]` for list and map literals, indexing, capture lists and arrays, so `req.json[User]()` would read like indexing. The usual `<>` parsing problems are solved without a turbofish: comparisons don't chain, explicit type arguments in expressions are rare, and a deterministic lookahead rule (as in C#) handles the rest (see [Grammar](https://github.com/tsootr/lang/blob/main/docs/reference/grammar.md#two-meanings)).
- **Explicit `impl`**, rather than Go's structural interfaces, means renaming a method cannot silently stop a type from satisfying an interface. It also tells tools exactly which types implement what.
- **Small generic system**: enough for collections, generic algorithms and typed APIs. It stops before the features that make type-level code hard to read and slow to compile.
- **No word for dynamic dispatch.** Rust writes `dyn Shape` and Swift `any Shape`, and both added the word after starting without it: it shows the cost, and it separates the type from the bound. Tsootr leaves it out. The type says the same thing without it, since a bound is always written `<T: Shape>`, and the two mistakes that the word prevents are errors here: calling a method that needs one known type, and writing an `impl` for the trait. What is lost is a visible sign of the allocation and of the call through a table.
