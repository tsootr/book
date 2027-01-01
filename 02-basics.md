# 2. Basics

Every program is made of the same small pieces: values such as numbers and text, names given to them, and statements that do something with them. This chapter covers those pieces: how a source file is laid out, how statements end, how to name values with `val` and `mut`, the built-in number, text and truth types, and how to convert between them. After it, you can read and write the simple statements that every later chapter builds on.


> The exact rules of this chapter are in the reference: [names and bindings](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#names). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Source files

- Source files are UTF-8 and use the `.tsr` extension.
- One directory is one module (see [10 — Modules](10-modules-and-packages.md)).
- Formatting is canonical: `tsootr fmt` produces the only accepted layout (4-space indentation, a 100-column soft limit, trailing commas in multi-line lists). CI can enforce it with `tsootr fmt --check`.

## Statements and semicolons

Statements end with `;`. Newlines are ordinary whitespace, so a statement can be broken across lines anywhere and the formatter wraps long lines freely.

```tsootr
val total = price * quantity;
val subtotal = price
    * quantity
    * (1.0 - discount);               // a line break is just whitespace
val title = raw_title
    .trim()
    .to_upper();
```

The rules:

1. **Every statement ends with `;`.** That covers declarations (`val`/`mut`), assignments, expression statements, `return`, `fail`, `break`, `continue`, `defer expr;`, `import …;` and top-level items without a body: `val X = …;`, `type T = …;`, `fn f(x: Int) -> Int => x * 2;`, `contract c(n: Int) = n > 0;`, and trait method signatures (`fn area(self) -> Float;`).
2. **Block-like expressions used as statements need no `;`:** `if`, `match`, `for`, `while`, `loop`, `scope`, `using`, `guard … else { }`, `defer { }`, and items that end with `}` (`fn … { }`, `struct`, `variant`, `impl`, `trait`, `test`). When such an expression is the right-hand side of a declaration, the declaration still ends with `;`:

   ```tsootr
   # val n = 3;
   val label = if n == 1 { "item" } else { "items" };
   ```

3. **The tail is the value.** A block's value is its last expression written **without** `;`. A block that ends with `;` has the value `()`. In a block whose expected type is `()` (a loop body, a `fn` without return type), a tail is treated as a statement, so the final `;` may be omitted. That is what keeps one-liners such as `{ self.n += 1 }` or `{ break outer }` short.

   ```tsootr
   fn area(w: Float, h: Float) -> Float {
       val a = w * h;
       a                    // no `;`: this is the return value
   }
   ```

4. **Commas separate list-like things:** struct fields, variant cases, `match`/`select`/`catch` arms (optional after an arm whose body is a `{ block }`), arguments, list items and struct-literal fields. A trailing comma is allowed everywhere and added by the formatter in multi-line lists.

A missing `;` is reported with a machine-applicable fix-it. The formatter puts one statement per line, so diffs stay line-oriented.

## Comments

```tsootr
# import std/math;
// line comment
/* block comment, /* nestable */ */

/// Doc comment for the next item. Markdown.
/// Code blocks inside doc comments are compiled and run as tests.
fn circle_area(r: Float) -> Float => math.PI * r * r;
```

A file can start with a doc comment for the whole module:

```tsootr fragment
//! Module-level doc comment, at the top of a file.
```

## Identifiers and naming

Identifiers are `[A-Za-z_][A-Za-z0-9_]*` (ASCII only, for predictable tooling). The compiler **enforces** naming conventions, because a convention that is guaranteed carries meaning:

| Kind | Style | Example |
|---|---|---|
| Types, traits, variant cases | `UpperCamel` | `HttpClient`, `NotFound` |
| Functions, variables, fields, modules | `snake_case` | `parse_header`, `max_retries` |
| Constants | `SCREAMING_SNAKE` | `MAX_BODY_SIZE` |
| Generic parameters | single `Upper` or `UpperCamel` | `T`, `Key` |

A leading `_` marks an intentionally unused binding (`_ignored`). `_` alone discards a value.

## Bindings

Every variable is declared with one of two keywords of the same length:

| Keyword | Meaning |
|---|---|
| `val` | immutable binding: can't be reassigned or mutated |
| `mut` | mutable variable: can be reassigned and mutated |

```tsootr
val xs = [1, 2, 3];
mut count = 0;
count += 1;

mut label: Str;            // declared now, assigned later
label = "ready";
val limit: Int;            // assigned exactly once on every path
if xs.len() > 2 { limit = 10 } else { limit = 100 }

val z = Float(3);          // explicit conversion
println("{label} {limit} {z}")
// Output: ready 10 3.0
```

Each of the following is rejected. Changing a `val`:

```tsootr compile_fail E0120
val xs = [1, 2, 3];
xs.push(4);                // error[E0120]: `xs` is a `val`
                           //   help: declare it with `mut xs = ...` (line 1)
```

Assigning to a name that was never declared:

```tsootr compile_fail E0122
total = 0;                 // error[E0122]: `total` is not declared
                           //   help: `mut total = 0`
```

Giving an integer where a `Float` is expected, since numbers are never converted silently:

```tsootr compile_fail E0201
val y: Float = 3;          // error[E0201]: expected `Float`, found an integer literal
                           //   help: write `3.0`, or convert with `Float(3)`
```

`val` immutability is **deep**: because values are never aliased ([06](06-memory.md)), nothing reachable from a `val` binding can change. The only exceptions are types built for synchronised mutation (`Mutex`, `Atomic`, `CheckedPtr`), whose methods take `self` read-only.

Prefer `val`. The lint `prefer-val` (warn) offers a fix-it for a `mut` variable that is never reassigned or mutated.

### Scoping rules

1. **Explicit declarations.** A variable exists only after its `val`/`mut` declaration. A bare `x = e` is always a reassignment, and an error if `x` isn't declared. Typos therefore can't create new variables, and a diff always shows whether a line declares or reassigns.
2. **No shadowing.** Inside a function, a name that is visible from an enclosing block can't be declared again. Sibling blocks may reuse a name: two consecutive `for` loops can each use `i`. The names that every file sees without an import, such as `println`, `max` or `log` (the *prelude*, [10](10-modules-and-packages.md#modules)), are the exception: your own declaration may reuse one, and it wins in its scope:

   ```tsootr
   val max = 10;          // your `max` hides the prelude's `max` function in this file
   println(max);
   // Output: 10
   ```

   So a name added to the prelude in a later version can't break your code. New prelude names also arrive only with a new edition ([10](10-modules-and-packages.md#editions)).
3. **Block scope.** A variable exists from its declaration to the end of its block:

   ```tsootr compile_fail E0121
   # val healthy = true;
   if healthy { val msg = "up" } else { val msg = "down" }
   println(msg);      // error[E0121]: `msg` is not in scope here
                      //   help: declare it before the `if`: `val msg: Str`
   ```

4. **Things that can't be reassigned:** `val` bindings, imports, function names, `for` loop variables and default-convention parameters (read-only borrows). `mut` and `own` parameters can be reassigned and mutated.
5. **Closures.** Inside a non-escaping closure, assigning to a `mut` variable of the enclosing function mutates it (an exclusive borrow for the duration of the call, see [04](04-functions.md#capture)). Escaping closures can't mutate the enclosing function's variables.
6. **Module level.** Only `val` is allowed at the top level of a file, and its value is evaluated at compile time (it may call `comptime` functions, see [15](15-metaprogramming.md)). `mut` at the top level is an error: there are **no mutable globals**. Process-wide state lives in values passed down from `main`, or in capabilities ([12](12-capabilities.md)).

```tsootr
val MAX_BODY_SIZE: Int = 10 * 1024 * 1024;
val GREETING = "hello";
```

Types are inferred **locally**, from the initialiser. Function signatures and struct fields always carry explicit types.

An empty list doesn't say what it holds. A later use in the same function can, such as `words.push("hi")`. When nothing does, write the type:

```tsootr compile_fail E0218
val words = [];            // error[E0218]: nothing says what the type of `words` is: only `List<_>` is known
                           //   help: write its type: `words: List<Int>`, for example
```

## Primitive types

| Type | Description | Literal examples |
|---|---|---|
| `Int` | 64-bit signed (the default integer) | `42`, `-7`, `1_000_000`, `0xff`, `0o17`, `0b1010` |
| `Int8` `Int16` `Int32` `Int64` `Int128` | sized signed | `Int8(5)` |
| `UInt` `UInt8`(`Byte`) `UInt16` `UInt32` `UInt64` `UInt128` | unsigned | `255u8` is **not** valid, use `UInt8(255)` |
| `Float` | 64-bit IEEE 754 | `3.14`, `1e-9`, `2.0` |
| `Float32` | 32-bit IEEE 754 | `Float32(0.5)` |
| `Float16` `BFloat16` | 16-bit floats, for GPU and model data ([19](19-gpu-programming.md)) | `Float16(0.5)` |
| `Bool` | `true`, `false` | |
| `Char` | Unicode scalar value | `'a'`, `'\n'`, `'\u{1F600}'` |
| `Str` | UTF-8 string (see [07](07-strings-and-collections.md)) | `"hi"`, `"""multi"""`, `r"raw\d+"` |
| `Duration` | time span, nanosecond precision | `150ms`, `2s`, `5m`, `1h`, `10us`, `3ns` |
| `()` | unit (no value) | `()` |
| `Never` | type of expressions that don't return (`return`, `fail`, `panic`) | |

`Int` and `Float` are the defaults. An integer literal can take any integer type and a float literal any float type from context (`b: UInt8 = 200`). Literals are range-checked at compile time.

The same rule applies to the exact number types of [std/math](https://github.com/tsootr/lang/blob/main/docs/std/math.md): a float or integer literal can take the type `Decimal` (`val price: Decimal = 19.99;` stores exactly 19.99, never a binary approximation), and an integer literal of any size can take the type `BigInt`.

Any type can accept literals, by implementing `From` ([09](09-traits-and-generics.md)) for them. `Path`, the type of file paths, implements `From<Str>`, so `fs.read_to_str("notes.txt")` works although the function takes a `Path`. Only a literal converts this way. A variable is converted by a visible call:

```tsootr
struct Celsius { degrees: Float }
impl From<Float> for Celsius {
    fn from(own x: Float) -> Celsius => Celsius { degrees: x };
}
fn is_warm(t: Celsius) -> Bool => t.degrees > 20.0;

println(is_warm(25.5));
val measured = 12.0;
println(is_warm(Celsius.from(measured)));
// Output:
// true
// false
```

### Arithmetic and overflow

- Integer overflow **panics** in all build modes. Silent wraparound is a security bug in services.
- `+%`, `-%`, `*%` wrap explicitly. `a.checked_add(b)` returns `Option<Int>`. `a.saturating_add(b)` clamps.
- Integer division by zero panics. `/` on integers truncates toward zero, and `%` is the remainder (its sign follows the dividend).
- The methods of the number types (`checked_add`, `div_euclid`, `sqrt`, `round`, bit methods…) are listed in [std/math](https://github.com/tsootr/lang/blob/main/docs/std/math.md).
- There are no implicit numeric conversions. `Int(x)` checks the range and panics if the value doesn't fit. `Int.try_from(x)` returns `Option<Int>`. `x.truncate<Int32>()` truncates on purpose.

### Duration literals

Services deal with time constantly, so durations are literals:

```tsootr
# val elapsed = 90s;
val timeout = 2s + 500ms;
sleep(100ms);
if elapsed > 1m { log.warn("slow") }
```

The units are `ns`, `us`, `ms`, `s`, `m`, `h` and `d`. A `d` is exactly 24 hours: useful for lifetimes such as `ttl: 30d`. A day on the calendar is a different thing ([std/time](https://github.com/tsootr/lang/blob/main/docs/std/time.md)).

`Int` and `Duration` don't mix: `2 * 1s` is fine (it scales), while `2 + 1s` is a type error.

## Strings: quick tour

```tsootr
# val id = 42;
val name = "world";
val s = "hello {name}, 1 + 1 = {1 + 1}";   // interpolation; `{{` for a literal brace
val path = r"C:\temp\{raw}";               // raw: no escapes, no interpolation
val sql = """
    SELECT id, name
    FROM users
    WHERE id = {id}
    """;                                   // multi-line, common indentation stripped
val body = r"""
    {"name": "Ada", "path": "C:\temp"}
    """;                                   // raw multi-line: quotes, braces and \ as written
```

There are four forms of string literal:

| Literal | Escapes (`\n`, `\"`, `\u{…}`) | Interpolation (`{expr}`) | Use it for |
|---|---|---|---|
| `"…"` | yes | yes | most text |
| `"""…"""` | yes | yes | text of several lines, or containing `"` |
| `r"…"` | no | no | short text full of `\` or `{`, such as regular expressions and Windows paths; it can't contain `"` |
| `r"""…"""` | no | no | text pasted as it is: JSON, SQL fixtures, expected output, patterns that contain `"` |

A `"""` literal can be on one line (`r"""{"id": 1}"""`) or span several. When the opening quotes end their line, that line break isn't part of the text, and the indentation common to every line, including the line of the closing quotes, is removed, so the literal can be indented with the code around it. A `"""` literal ends at the first `"""`; text that contains `"""` itself needs an ordinary string with `\"`.

Choose a raw literal when the text has braces you don't want interpolated. In `"…"` and `"""…"""`, a literal brace is written `{{` or `}}`; in a raw literal, `{` is an ordinary character:

```tsootr
val user = "ada";
println("{{\"user\": \"{user}\"}}");      // interpolated: braces doubled, quotes escaped
println(r"""{"user": "ada"}""");             // raw: written as it is
// Output:
// {"user": "ada"}
// {"user": "ada"}
```

Interpolated values must implement `Show`. Format specifiers come after `:`: `"{price:.2}"`, `"{n:>8}"`, `"{bytes:x}"`, `"{value:?}"` (debug form). The compiler checks that the specifier fits the type: `:.2` on an `Int` is an error. The full list is in [str](https://github.com/tsootr/lang/blob/main/docs/std/str.md#interpolation-and-formatting).

> Interpolating into SQL/HTML/shell strings is caught by the type system: `sql.query` takes a `SqlTemplate`, not a `Str`, and the interpolation becomes a bound parameter. `html"…"` escapes each value for its position in the page. See [14](14-building-a-web-service.md#sql) and [15](15-metaprogramming.md#template-literals).

## Tuples

```tsootr
val pair = (1, "one");
val (n, word) = pair;
println(pair.0);
// Output: 1
```

Tuples are for short-lived groupings. Prefer a named struct for anything public. The linter flags tuples with more than 3 elements in public signatures.

## Type conversions summary

| From → To | How |
|---|---|
| numeric → numeric (lossless) | `Int64(x)` (compile-time checked when lossless) |
| numeric → numeric (may fail) | `Int32.try_from(x)` → `Option<Int32>` |
| anything → `Str` | `x.to_str()` or interpolation (requires `Show`) |
| `Str` → number | `"42".parse<Int>()` → `Int`, fails with `ParseIntError` (`ParseFloatError` for floats) |
| literal → a type that implements `From` for it | automatic where the type is expected: `val p: Path = "a.txt";` |
| variant ↔ integer | `@repr(Int)` variants: `Status.from_int(n)` → `Option<Status>`, `s.to_int()` |

## Program entry point

```tsootr fragment
fn main() -> () { ... }                       // exits 0, or 101 on panic
fn main() -> () fails Error { ... }           // an error prints and exits 1
fn main(args: List<Str>) -> () fails Error;    // command-line arguments (also `env.args()`)
```

For subcommands, options and generated help, parse the arguments with [std/cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md).

`fails Error` means that `main` may stop with an error instead of finishing normally; the error is printed ([08](08-errors.md)). `main` implicitly holds every standard capability (`Clock`, `Net`, `Fs`, `Env`, `Rand`, `Log`, `Stdio`). See [12 — Effects & capabilities](12-capabilities.md).

## Design rationale

- **`val` and `mut`.** `val`/`mut` are short, of equal length, and familiar (`val` from Kotlin and Scala, `mut` from Rust). `val` also matches Tsootr's value semantics. Declaring on first assignment, as Python, Ruby and CoffeeScript do, was considered and rejected. In CoffeeScript it led to typos silently creating variables and outer variables silently changing the meaning of inner assignments ([references](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#research-references)).
