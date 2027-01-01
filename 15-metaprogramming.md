# 15. Metaprogramming: `comptime`, derives and attributes

Service code needs a lot of generated code: JSON and SQL mapping, validation, routing, OpenAPI schemas. Tsootr provides **one** metaprogramming mechanism: ordinary Tsootr code that runs at compile time, with typed reflection. There are no text macros, no token macros and no external code generators.


> The exact rules of this chapter are in the reference: [compile-time code and attributes](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#compile-time). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## `comptime` evaluation

```tsootr
val TABLE: [UInt32; 256] = comptime crc32_table();

fn crc32_table() -> [UInt32; 256] {
    mut t: [UInt32; 256] = [0; 256];
    for i in 0..256 {
        mut c = UInt32(i);
        for _ in 0..8 {
            c = if c & 1 == 1 { (c >> 1) ^ 0xEDB88320 } else { c >> 1 };
        }
        t[i] = c;
    }
    t
}

println(TABLE[1]);     // read from the table built by the compiler
// Output: 1996959894
```

- `comptime expr` evaluates `expr` during compilation. Any function can run at compile time if it doesn't need capabilities. Compile-time code is **pure and sandboxed**: it has no I/O, except `comptime.embed_file("schema.sql")` and `comptime.embed_bytes("logo.png")`, which read files inside the package, as text and as bytes, and record them as build inputs.
- A `comptime fn` can be called only by code that runs during compilation. Write it for functions that look at types ([reflection](#reflection)); any other function works in both places.
- The initialiser of a module-level `val` is implicitly `comptime`. Its value is read-only and lives as long as the program, so its type can't hold something that changes or is destroyed, such as a `CheckedPtr` or a file.
- A function parameter marked `comptime` receives a compile-time value, and the function is compiled once per value ([04](04-functions.md#compile-time-parameters)); a generic can take a `comptime N: Int` length ([09](09-traits-and-generics.md#length-parameters)).
- `comptime assert(cond, msg)` checks a condition during compilation, typically on `comptime` parameters; a failure is a compile error at the call that caused it.
- Compile-time evaluation has a step budget (configurable) so builds can't hang.

## Reflection

Inside `comptime` code, types are values of type `Type` and can be inspected:

```tsootr
# struct User { id: Int, email: Str, name: Str }
comptime fn field_names(ty: Type) -> List<Str> {
    ty.fields().map(fn(f) => f.name)
}

val USER_COLUMNS = comptime field_names(User);   // ["id", "email", "name"]
println(USER_COLUMNS.len());
// Output: 3
```

| API | Returns |
|---|---|
| `ty.name()` | `"User"` |
| `ty.kind()` | `.Struct`, `.Enum`, `.Primitive`, … |
| `ty.fields()` | the fields of a struct: `f.name`, `f.ty`, `f.is_pub`, `f.has_default`, and `f.default()` for the code of its default value |
| `ty.variants()` | the variants of an enum: `v.name`, `v.fields`, and `v.pattern()` for the pattern that matches it |
| `ty.implements(Trait)` | `Bool` |
| `ty.attributes()` | the names of the attributes on the declaration |
| `ty.doc()`, `f.doc()`, `v.doc()` | the text of the `///` comment |

Reflection is available **only at compile time**. Release builds keep no runtime type information besides what derives generate, so binaries stay small and the cost is predictable.

## Derives

A derive is a `comptime` function that receives a type and returns an `impl` as code. Write one with `quote`:

```tsootr
# trait Columns { fn columns() -> List<Str>; }
/// A derive that generates `fn columns() -> List<Str>` for SQL mapping.
pub derive Columns(ty: Type) -> Impl
    attrs { column: Option<Str> = none, skip: Bool = false }
{
    val names = ty.fields()
        .filter(fn(f) => !f.has_attr("skip"))
        .map(fn(f) => f.attr("column") ?? f.name);
    quote {
        impl Columns for {ty} {
            fn columns() -> List<Str> => {names};
        }
    }
}

@derive(Columns)
struct Customer {
    id: Int,
    @column("email_address") email: Str,
    @skip cache: Option<Str>,
}

println(Customer.columns().join(", "));
// Output: id, email_address
```

- `quote { … }` is a piece of code, a value of type `Code`. `{expr}`, with no space after the `{`, inserts a value, a type or another piece of code into it. A `{` followed by a space or a line break is an ordinary brace. The generated code is **type-checked like hand-written code**, and errors point at both the derive and the use site.
- A string is inserted as a string literal. To insert a name, write `ident(…)`: `self.{ident(f.name)}` is `self.email` for the field `email`.
- On a type with type parameters, such as `Page<T>`, the compiler adds them to the `impl` block: `impl<T: Columns> Columns for Page<T>`.
- `tsootr expand src/users.tsr` prints the code that each derive generated, so you can inspect it.
- Derives can only *add* `impl` blocks and associated items. They cannot rewrite or delete the code they are attached to. What you read is what runs.

## Attributes

An attribute is written on the line above the declaration it annotates (an item, an enum variant, or a field of a struct or a variant). There are two equivalent spellings:

- **one attribute**: `@name`, `@name(value)` or `@name(a, b: c)`;
- **an attribute block**, several attributes at once: `@{ name, name: value, name: (a, b: c) }`.

`@{ inline, deprecated: "use X" }` is exactly `@inline @deprecated("use X")`, and `@{ data: (rename: "customerId", default) }` is exactly `@data(rename: "customerId", default)`. Both spellings can be mixed on one declaration, but each attribute name may appear only once. The formatter puts a block on its own line, and splits it into one entry per line when it is too long.

Attributes read by the compiler itself:

| Attribute | Meaning |
|---|---|
| `@derive(A, B)` | generate trait impls |
| `@repr(Int)`, `@repr(C)`, `@repr(packed)` | memory representation ([05](05-structs-and-enums.md#memory-layout)) |
| `@inline`, `@inline(never)`, `@cold` | optimisation hints |
| `@kernel` | a thread kernel: the function runs on the GPU once per thread; it must follow the kernel rules ([19](19-gpu-programming.md#kernels)) |
| `@tile_kernel` | a tile kernel: the function runs once per program on whole tiles; runs on GPUs and NPUs ([19](19-gpu-programming.md#tile-kernels)) |
| `@tune(name: [values…], …)` | on a kernel with `comptime` parameters: measures each combination on first use per device and keeps the fastest ([gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#speed)) |
| `@multiversion(levels: [...])` | compiles a function once per processor level and picks the fastest one the machine supports when the program starts ([simd](https://github.com/tsootr/lang/blob/main/docs/std/simd.md#processor-levels-and-multiversion)) |
| `@secret` | on a type: its values must not decide a branch or an index; checked by the `secret-branch` lint ([crypto](https://github.com/tsootr/lang/blob/main/docs/std/crypto.md#constant-time-operations)) |
| `@open` | on a `pub` struct: every field has the struct's visibility ([05](05-structs-and-enums.md#field-visibility)) |
| `@deprecated("use X")` | warns where it is used |
| `@must_use` | ignoring the return value is an error |
| `@internal` | public for technical reasons only: `tsootr doc` leaves it out |
| `@tailrec` | the function calls itself without needing more memory ([04](04-functions.md#recursion-and-tail-calls)) |
| `@test`-family: `@skip`, `@only`, `@slow`, `@integration`, `@timeout`, `@flaky`, `@cases`, `@deterministic` | see [11](11-testing.md) |
| `@extern(c, "name")`, `@blocking` | interop (see [calling C](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#calling-c)) |
| `@system`, `@extern_callback(c)` | the system layer; only in the standard library, the runtime, and packages that ask for it ([system layer](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#system-layer)) |

### Attributes read by derives

All other attributes are declared by derives. They are only valid on a type that lists that derive in `@derive(…)`, or on the variants and fields of such a type:

| Derive | Attributes it reads |
|---|---|
| `Data` (JSON, TOML, YAML) | on fields: `data: (rename: "x", skip, flatten, default)`, also on the type: `data: (tag: "kind")` / `data: (untagged)` |
| `Xml` | on fields: `xml: (rename: "x", attribute, text, wrapper: "items", skip, default, flatten)`, on the type: `xml: (rename: "x", rename_all: "PascalCase", namespace: "uri", deny_unknown)` |
| `Wire` | on fields and variants: `wire: n` (the field number, required); on the type: `wire: (reserved: [n, …], unknown: Variant)` |
| `Row` (SQL) | on fields: `sql: (column: "x", primary_key)` |
| `Validate` | on fields: `validate: (len: 1..100, email, range: 0..=150)` |
| `Error` | on variants or the struct: `msg: Str` (required; a template using field names), `code: Str`, `source: Field` |
| `Problem` | on variants or the struct: `status: Int = 500`, `private: List<Field> = []` |

```tsootr
@derive(Error, Problem, Debug)
enum ApiError {
    @{ status: 404, msg: "item {id} not found" }
    NotFound(id: Int),

    @{ status: 422, msg: "{reason}" }
    Invalid(reason: Str),
}
```

**A derive declares the attributes it reads**, with their types and whether they are required, in an `attrs { … }` clause:

```tsootr fragment
pub derive Problem(ty: Type) -> Impl
    attrs { status: Int = 500, private: List<Field> = [] }
{
    val arms = ty.variants().map(fn(v) => quote {
        {v.pattern()} => {v.attr("status")},
    });
    quote {
        impl Problem for {ty} {
            fn status(self) -> Int { match self { {arms} } }
        }
    }
}
```

- `attrs { name: Type = default, … }` declares each attribute. An attribute without a default is required on every variant (or on the struct).
- `v.attr("status")` reads a variant's value at compile time, `ty.attr("…")` a type's, and `f.attr("…")` a field's (as in the `Columns` example above). The value has the type that the clause declares, so `v.attr("status")` is an `Int`, and 500 where the attribute isn't written. A name that the clause doesn't declare is a compile error.
- An attribute of type `Field` (or `List<Field>`) names fields of the same variant, as in `source: cause` or `private: [since]`. The compiler checks that those fields exist.
- A `Bool` attribute written without a value is `true`, as `@skip` above. An attribute of type `Option<T>` is written with a value of type `T`, as `@column("email_address")`.
- An attribute with several values has the type of a struct, whose fields are the names:

```tsootr
# trait Options { fn options() -> Str; }
struct OptionAttrs { short: Option<Char> = none, env: Option<Str> = none, hidden: Bool = false }

derive Options(ty: Type) -> Impl
    attrs { option: OptionAttrs = OptionAttrs {} }
{
    mut text = "";
    for f in ty.fields() {
        val a = f.attr("option");
        if a.hidden { continue; }
        text += "--{f.name} {a.short:?} {a.env:?} {f.doc()}\n";
    }
    quote { impl Options for {ty} { fn options() -> Str => {text}; } }
}

@derive(Options)
struct Server {
    /// Port to listen on.
    @option(short: 'p', env: "PORT") port: Int = 8080,
    @option(hidden) trace: Bool = false,
}

print(Server.options());
// Output: --port some('p') some("PORT") Port to listen on.
```


An attribute that neither the compiler nor any listed derive reads is an error (`unused-attribute`), so typos never pass silently:

```
error[E1301]: unknown attribute `staus` on variant `NotFound`
  --> src/api.tsr:3:8
   |
 3 |     @{ staus: 404, msg: "item {id} not found" }
   |        ^^^^^ not read by any derive on `ApiError`
   = help: did you mean `status` (from `Problem`)?
   = note: valid attributes here: msg, code, source (Error); status, private (Problem)
```

## Example: validation + JSON in one declaration

```tsootr
# import std/http;
# import std/http.{Request, Response, Status};
@derive(Data, Validate, Debug)
struct SignUp {
    @validate(email)            email: Str,
    @validate(len: 8..128)      password: Str,
    @validate(range: 13..=150)  age: Int,
    @data(rename: "marketingOptIn", default)
    marketing_opt_in: Bool,
}

fn handle_signup(req: Request) -> Response
    fails http.BadRequest, ValidationFailed
{
    val body = try req.json<SignUp>();     // decodes and validates: 400 or 422 with every failing field
    Response.text(Status.Created, "welcome {body.email}")
}
```

## Template literals

A **template literal** is a string literal prefixed with a tag: `sql"…"`, `html"…"`, `url"…"`, `shell"…"`. The tag names a type that implements the `TemplateFormat` trait. The format decides, **at compile time**, how the literal's text is parsed and how each `{value}` is checked and inserted. The result is a typed value (`SqlTemplate`, `Html`, `Url`, …), never a plain `Str`, so a function that needs safe SQL or HTML can demand it in its signature.

```tsootr fragment
pub trait TemplateFormat {
    type Output;         // what a literal gives
    type Plan;           // what `parse` finds out about the text
    type Value: Copy;    // what each `{value}` becomes
    comptime fn parse(text: Str, slots: List<Slot>) -> Self.Plan fails TemplateError;
    fn build(plan: Self.Plan, values: List<Self.Value>) -> Self.Output;
}
```

- `parse` runs inside the compiler. It receives the literal text without its values, and a `Slot` for each value: its place in the text, its static type and its format specifier. It checks the text (well-formed SQL placeholders, balanced HTML tags) and decides how every slot is handled: escaped, bound as a parameter, rejected. An error it returns is a compile error pointing into the literal.
- `build` runs at run time with the values, following the plan. It does no parsing.
- A value whose type is `Value`, or converts to it with `From`, is passed as it is. Any other value is passed as text if `Value` implements `From<Str>`, and is a compile error if not.
- The tag is resolved like any name: `html` is in scope through `import std/html`. A library can define its own formats, such as `css"…"` or `graphql"…"`, by implementing the trait. [std/template](https://github.com/tsootr/lang/blob/main/docs/std/template.md) shows how.

| Format | Module | Output | Slots become |
|---|---|---|---|
| `sql"…"` | [std/sql](https://github.com/tsootr/lang/blob/main/docs/std/sql.md) | `SqlTemplate` | bound parameters |
| `html"…"` | [std/html](https://github.com/tsootr/lang/blob/main/docs/std/html.md) | `Html` | values escaped for their position, or component calls |
| `xml"…"` | [std/xml](https://github.com/tsootr/lang/blob/main/docs/std/xml.md) | `XmlDoc` | values escaped for their position |
| `url"…"` | [std/encoding](https://github.com/tsootr/lang/blob/main/docs/std/encoding.md#url) | `Url` | percent-encoded parts |
| `term"…"` | [std/term](https://github.com/tsootr/lang/blob/main/docs/std/term.md#styles-styled-and-term) | `Styled` | styled values keep their style; other values become plain text, with control characters made visible |
| `re"…"` | [std/regex](https://github.com/tsootr/lang/blob/main/docs/std/regex.md#the-re-literal) | `Regex` | none: the pattern is checked and compiled at compile time |
| `shell"…"` | [std/os](https://github.com/tsootr/lang/blob/main/docs/std/os.md#other-programs-command-capability-programs) | `Command` arguments | separate arguments, never parsed by a shell |

## Design rationale

- **One mechanism** (Zig's `comptime`) instead of the three or four that C++ and Rust have (templates, constexpr, macro_rules, proc-macros, build scripts).
- **Typed, additive derives** stay readable and keep IDEs and AI tools working: there is no hidden DSL whose syntax they have to guess, and `tsootr expand` shows the truth.
- **Sandboxed compile-time code** keeps builds reproducible and safe (no network access during compilation).
