# 1. Getting started

This chapter gets a first Tsootr program running. You will write "Hello, world", create a project with the `tsootr` tool, and read a small program that uses variables, a function, a list and a loop. Every feature it touches is explained properly in the next chapters; here the goal is to see the shape of the language.

The name Tsootr comes from the Malagasy word *tsotra*, "simple" or "smooth". It is pronounced roughly "TSOO-tr".

Tsootr is a compiled language for people who build services: web APIs, background workers, command-line tools that go with them. It rests on three convictions:

1. **Values, not pointers.** Every variable holds its own value. A function can *borrow* a value for the duration of a call, but nothing can keep a hidden reference to your data. This one rule removes a whole family of bugs where two parts of a program change the same data without knowing it, and it does so without a background memory collector ([06](06-memory.md)).
2. **Concurrency should look like ordinary code.** A function that calls the network looks the same as one that does arithmetic. Work that runs at the same time is started inside a `scope`, which doesn't end until that work finishes, so nothing outlives the data it uses ([13](13-concurrency.md)).
3. **If it is hard to test, the language failed.** Side effects (the clock, the network, files, random numbers, environment variables) are *capabilities* declared in function signatures, and tests replace them with fakes ([12](12-capabilities.md)).

> **Status.** The compiler is being built: it checks, runs and formats programs, and builds them for Linux on x86-64. A large part of the standard library is still missing, so many examples don't run yet ([development plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/development-plan.md)). The outputs of the examples that run are checked by tests; the others were written by hand to show the intended behaviour.

## Hello, world

Create a file named `hello.tsr`:

```tsootr
fn main() -> () {
    println("Hello, world!")
}
// Output: Hello, world!
```

and run it:

```
$ tsootr run hello.tsr
Hello, world!
```

- `fn main() -> ()` declares the function where the program starts. `-> ()` says that it returns nothing useful: `()`, pronounced "unit", is the type with a single, empty value.
- `println` prints a line. It is in the *prelude*, the set of names available in every file without an `import`.

Text in double quotes can contain values between `{` and `}`; this is called *string interpolation*:

```tsootr
fn main() -> () {
    val name = "Tsootr";
    val year = 2026;
    println("Hello from {name}, {year - 2020} years in the making")
}
// Output: Hello from Tsootr, 6 years in the making
```

`val` gives a name to a value that never changes. The `// Output:` comment shows what the program prints.

## Creating a project

A real program has several files, tests and dependencies. `tsootr new` creates a project:

```
$ tsootr new scores
$ cd scores
$ ls -R
tsootr.toml  src/
src:
main.tsr
```

`tsootr.toml` describes the project: its name, version and dependencies ([10](10-modules-and-packages.md#packages)). `src/main.tsr` holds `main`. From inside the project:

```
tsootr run                # build (debug) and run
tsootr test               # run all tests
tsootr fmt                # format the code; the format isn't configurable
tsootr build --release    # build a program without contract checks, in target/release
```

Tsootr compiles ahead of time to native code. Debug builds are tuned to compile fast; release builds produce one self-contained executable file (about 1–2 MB for a small HTTP server). Every command is listed in the [CLI reference](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#the-tool).

## A first program

Replace the contents of `src/main.tsr` with:

```tsootr
/// The average of the scores, or 0.0 for an empty list.
fn average(scores: List<Int>) -> Float {
    if scores.is_empty() {
        return 0.0;
    }
    mut total = 0;
    for s in scores {
        total += s;
    }
    Float(total) / Float(scores.len())
}

fn main() -> () {
    val scores = [72, 95, 88, 61];
    println("average: {average(scores)}")
}
// Output: average: 79.0
```

Line by line:

- `///` starts a *doc comment*: documentation for the function below it, shown by editors and turned into the API documentation of a package.
- `fn average(scores: List<Int>) -> Float` declares a function that takes a list of integers and returns a floating-point number. Parameter types and the return type are always written out ([04](04-functions.md)).
- `mut total = 0` declares a variable that can change, unlike `val`. Its type, `Int`, is inferred from `0` ([02](02-basics.md)).
- `for s in scores { … }` runs the block once for each element of the list ([03](03-control-flow.md)).
- `Float(total)` converts the integer to a float. Tsootr never converts numbers silently, so mixing `Int` and `Float` without a conversion is a compile error.
- The last expression of a function body, written without `;`, is its result: here the division.
- `[72, 95, 88, 61]` creates a `List<Int>` ([07](07-strings-and-collections.md)). `average(scores)` *borrows* the list: the function can read it during the call, and `main` still owns it afterwards ([06](06-memory.md)).

## How to read this book

The chapters build on each other: chapters 2 to 9 teach the language itself, chapters 10 to 13 how programs are organised, tested and made concurrent, and chapter 14 builds a web service with all of it. Chapters 15 to 19 cover advanced topics you can read when you need them. The [language reference](https://github.com/tsootr/lang/blob/main/docs/reference/README.md) states the exact rules, and the [standard library reference](https://github.com/tsootr/lang/blob/main/docs/std/README.md) documents every module.

## The shape of a Tsootr program

A one-page map of the syntax you will meet in the next chapters:

| Concept | Tsootr |
|---|---|
| Immutable binding | `val x = 1` |
| Mutable variable | `mut x = 1` |
| Function | `fn add(a: Int, b: Int) -> Int { a + b }` (the return type is always written, `-> ()` included) |
| Struct | `struct Point { x: Float, y: Float }` |
| Sum type | `variant Shape { Circle(r: Float), Rect(w: Float, h: Float) }` |
| Interface | `trait Show { fn show(self) -> Str }` |
| Generic | `fn max<T: Ord>(own a: T, own b: T) -> T` |
| Closure | `fn(u) => u.active`, `fn(x: Int) -> Int { x * 2 }` |
| Optional | `Option<Str>`, `none`, `x ?? default`, `a?.b` (no unwrap) |
| Fallible | `-> Int fails ParseError`, `try`, `catch`, `fail` |
| Concurrency | `scope { spawn work() }` |
| Effect | `fn now() -> Time with Clock` |
| Test | `test "it works" { expect(1 + 1 == 2) }` |

## What Tsootr is not

- **Not a systems language.** There are no raw pointers, no inline assembly and no manual allocation. Interop with C exists but stays at the edges (see [calling C](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#calling-c)).
- **No background memory collector.** Memory is freed at a predictable point: when the variable that owns it goes out of scope ([06](06-memory.md)).
- **Not "clever".** There is no inheritance, no function overloading, no implicit conversions, no exceptions and no user-defined operators beyond a fixed set of traits. When there are two ways to write something, the formatter or the linter picks one.
