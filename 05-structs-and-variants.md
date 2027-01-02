# 5. Structs, variants and tuples

Programs model things: a user, an order, the result of a payment. Tsootr has two ways to define such data. A **struct** groups several values that all exist together: a user has an id *and* an email *and* a name. A **variant** is one of several alternatives: a payment is *either* approved *or* declined with a reason. This chapter shows how to declare, build and read both, how to attach methods to them with `impl`, and how attributes such as `@derive` give them standard behaviour. Behaviour shared by many types comes later, with [traits](09-traits-and-generics.md).


> The exact rules of this chapter are in the reference: [types](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#types). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Structs

```tsootr
export readonly struct User {
    id: UserId,
    email: Str,
    name: Str,
    roles: List<Role> = [],    // default value
    created_at: Time,
}
```

Fields are separated by commas, with an optional trailing comma (`struct Point { x: Float, y: Float }`). The same rule applies to variant cases. A field has no visibility of its own: whoever can see the struct can use its fields. A struct without `export` can't be named outside its module at all. The word `readonly` limits what other packages can do, as [below](#field-visibility). Visibility is covered in [10](10-modules-and-packages.md#visibility).

### Construction

A struct is created with a **literal**, and every field without a default must be given:

```tsootr
val u = User { id: UserId(1), email: "a@b.c", name: "Ada", created_at: Time.now() };
```

- Shorthand: `User { id, email, name, created_at }` when local variables have the same names.
- Update syntax: `User { name: "Grace", ..u }` (moves or copies the remaining fields from `u`, using the usual rules).
- Another package can't build a `readonly` or `opaque` struct with a literal. The package of the struct provides a constructor function (by convention `new` or `from_…`) that can validate:

```tsootr
impl User {
    fn new(own email: Str, own name: Str, now: Time) -> Option<User> {
        guard email.contains('@') else { return none; }      // invalid: no user
        User { id: UserId.generate(), email, name, created_at: now }
    }
}
```

There are no constructors with special syntax and no destructors except `Drop` ([06](06-memory.md#raii-and-drop)).

### Field visibility

Inside a package, a struct has no secrets: every module that can see it can read and change its fields. For other packages, the struct says once what they can do:

| Written | Read fields | Change fields | Build with a literal |
|---|---|---|---|
| `export struct` | yes | yes | yes |
| `export readonly struct` | yes | no | no |
| `export opaque struct` | no | no | no |

`User` is `readonly`, and that is on purpose. Another package can't build a `User` with a literal, so every `User` it gets went through `User.new` and has an email that contains `@`. It can read `u.email`, but it can't change it.

Some structs are only data, such as coordinates, settings or a parsed record. There is nothing to check, so a plain `export` is right:

```tsootr
export struct Point {
    x: Float,
    y: Float,
}

val p = Point { x: 1.0, y: 2.0 };   // allowed in any package
```

Use `opaque` when other packages shouldn't even know which fields there are, so that you can change them later.

Rules:

- `readonly` and `opaque` stand only on a struct with plain `export`. Elsewhere they would change nothing, so they are an error.
- A struct with a type invariant ([16](16-contracts.md#type-invariants)) and `export` is `readonly` or `opaque`, because other packages could break the invariant.
- `readonly` is about the fields themselves. Another package can replace the whole value, and call methods with `mut self` on it.

```tsootr compile_fail E1203
export struct Range {           // error[E1203]: other packages can change the fields of `Range`, so its invariant can't be kept
    from: Int,                  //   help: write `export readonly struct Range` or `export opaque struct Range`
    to: Int,
    invariant from <= to,
}
```

The exact rules are in the reference: [types](https://github.com/tsootr/lang/blob/main/docs/reference/L0024.md).

### Field access and mutation

```tsootr
mut u = load_user();
u.name = "Ada Lovelace";           // u must be `mut`
println(u.email);
// Output: ada@example.com
```

### Newtypes

A one-field tuple struct creates a distinct type at zero cost. It is the main tool for avoiding "stringly typed" APIs:

```tsootr
export struct UserId(Int);

fn find(id: UserId) -> Option<User> { none }

_ = find(UserId(42));       // OK
val id = UserId(42);
val raw: Int = id.0;        // the wrapped value
```

A plain `Int` is not a `UserId`, so mixing them up is a compile error:

```tsootr compile_fail E0201
_ = find(42);               // error[E0201]: expected `UserId`, found `Int`
```

The field of a newtype is as visible as the newtype, like any field ([field visibility](#field-visibility)). So there are two kinds of newtype:

- **A plain label**, which any package may build and unwrap, has a plain `export`:

  ```tsootr fragment
  export struct UserId(Int);     // other packages can write UserId(42) and id.0
  ```

- **A checked value**, such as an email address, is `opaque`. Its package offers a function that checks the input, so other packages have only valid values:

  ```tsootr
  export opaque struct Email(Str);

  impl Email {
      fn parse(s: Str) -> Option<Email> {
          guard s.contains('@') else { return none; }
          Email(s)
      }
      fn as_str(self) -> Str { self.0 }
  }
  ```

Another package can't skip the check:

```text
val e = Email("junk");      // error[E1202]: field `0` of `Email` can't be given here: `Email` is `opaque` outside its package
                            //   help: use a function of `Email`, such as `Email.parse`
```

A newtype can reuse the behaviour of the type it wraps with `@derive(Eq, Ord, Hash, Data)`: an `Email` compares and hashes like the `Str` inside it. A newtype over a [plain](06-memory.md#plain-types) value, such as `UserId(Int)`, can add `Plain`, and is then copied implicitly. `Show`, the text for users, is written by hand. `@derive` is explained in [attributes and `derive`](#attributes-and-derive) below.

### Unit and tuple structs

```tsootr
struct Marker;
struct Rgb(UInt8, UInt8, UInt8);

val sky = Rgb(135, 206, 235);
val Rgb(red, _, blue) = sky;             // or `sky.0` and `sky.2`
```

## Variants (sum types)

A variant value is exactly one of its cases. A case may carry data.

```tsootr
variant Shape {
    Circle(radius: Float),
    Rect(w: Float, h: Float),
    Point,
}

val s = Shape.Circle(radius: 2.0);
val t: Shape = .Rect(w: 1.0, h: 3.0);    // leading-dot form when the type is known
```

- Case payloads use named fields (preferred) or positional fields (`Num(Float)`).
- Variants are matched exhaustively ([03](03-control-flow.md#match)).
- Variants whose cases carry no data can give each case an integer value. The `@repr(Int)` line above the variant (an *attribute*, explained in the next section) says that the variant is stored as an integer:

```tsootr
@repr(Int)
variant Priority { Low = 1, Medium = 5, High = 10 }
```

### Recursive variants

Recursive types need indirection through `SinglePtr` ([06](06-memory.md#singleptrt-a-single-owner-on-the-heap)):

```tsootr
variant Json {
    Null,
    Bool(Bool),
    Num(Float),
    Str(Str),
    Array(List<Json>),            // List already provides indirection
    Object(Map<Str, Json>),
}

variant Expr {
    Lit(Float),
    Neg(SinglePtr<Expr>),
    Bin(op: Op, lhs: SinglePtr<Expr>, rhs: SinglePtr<Expr>),
}
```

### Built-in variants

`Option<T>` (`some(x)` or `none`) represents absence. There is no `T?` shorthand: the type is always spelled out. `Result<T, E>` is an ordinary variant for storing failures as values. Functions declare failure with a `fails` clause instead (see [08](08-errors.md)).

## Attributes and `derive`

### Attributes

An **attribute** is a note written on the line just above a declaration, starting with `@`. It gives the compiler (or a library) extra instructions about that declaration, without changing how the declaration itself reads:

```tsootr
@repr(Int)                          // store this variant as an integer
variant Level { Low = 1, High = 10 }

@deprecated("use `find_by_email`")  // warn every caller
fn find_user(email: Str) -> Option<User> { none }
```

The attributes you will meet most often are listed in [15](15-metaprogramming.md#attributes). An attribute that nothing reads is a compile error, so a misspelled one never goes unnoticed.

### `@derive`: generated behaviour

A new type can't do much on its own. It can't be compared with `==`, printed, used as a map key or converted to JSON until that behaviour is written. For most types the behaviour is obvious: compare every field, print every field. **`@derive(…)` asks the compiler to write it for you:**

```tsootr
# import std/json;
@derive(Eq, Debug, Data)
struct Version { major: Int, minor: Int, patch: Int }

val a = Version { major: 1, minor: 2, patch: 0 };
val b = Version { major: 1, minor: 2, patch: 0 };
println(a == b);           // `Eq` compares field by field
println("{a:?}");          // from `Debug`
val text = json.encode(a); // {"major":1,"minor":2,"patch":0}: from `Data`
// Output:
// true
// Version { major: 1, minor: 2, patch: 0 }
```

Nothing is automatic: without `@derive(Eq)`, `a == b` is a compile error. That way, every capability of a type is visible in its declaration.

| Derive | Gives the type | More in |
|---|---|---|
| `Eq` | `==` and `!=` | [09](09-traits-and-generics.md#standard-traits) |
| `Ord` | `<`, `<=`, `>`, `>=`, `.cmp()` (compares fields in declaration order) | [09](09-traits-and-generics.md#standard-traits) |
| `Hash` | can be used as a `Map` key or in a `Set` | [07](07-strings-and-collections.md) |
| `Show` | `"{v}"` formatting for users | [07](07-strings-and-collections.md) |
| `Debug` | `"{v:?}"` formatting for developers, with field names (used in test failures) | [11](11-testing.md) |
| `Copy` | `.copy()`, an explicit duplicate | [06](06-memory.md#copy) |
| `Plain` | copied implicitly, like numbers (small types only) | [06](06-memory.md) |
| `Default` | `T.default()` | [09](09-traits-and-generics.md#standard-traits) |
| `Data` | `json.encode` / `json.decode`, and the same for `toml` and `yaml` | [std/json](https://github.com/tsootr/lang/blob/main/docs/std/json.md#the-data-derive) |
| `Xml` | `xml.encode` / `xml.decode` | [std/xml](https://github.com/tsootr/lang/blob/main/docs/std/xml.md) |
| `Wire` | `wire.encode` / `wire.decode` / `wire.view`, and Protocol Buffers | [std/wire](https://github.com/tsootr/lang/blob/main/docs/std/wire.md) |
| `Error`, `Problem` | can be used as an error, and as an HTTP error response | [08](08-errors.md#designing-error-types) |

On a variant, `Debug` shows the case name and its data, without the variant's name: `Circle(radius: 2.0)`, `Some(Point { x: 1, y: 2 })`. `Show` can be derived only for a variant whose cases have no data, and shows the case name (`Red`); other types write their `Show` by hand, because text for users needs choices that a derive can't make. The exact rules are in [how values are shown](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#built-in-types--how-values-are-shown).

A derive is checked like hand-written code: deriving `Eq` on a type with a field that can't be compared is an error that names the field.

### Several attributes at once: `@{ … }`

A declaration can need several attributes. Instead of writing each one with its own `@`, list them in an **attribute block**:

```tsootr
@{ inline, deprecated: "use `find_by_email`" }
fn lookup_user(email: Str) -> Option<User> { none }
```

The block is exactly the same as writing the attributes one by one: `@{ inline, deprecated: "use X" }` means `@inline @deprecated("use X")`. Inside the block:

- `name` alone switches the attribute on (`inline`);
- `name: value` gives it one value (`deprecated: "use X"`);
- `name: (a, b: c)` gives it several values, as in `@name(a, b: c)`.

Blocks are most useful on variant cases. Some derives need a value for each case, such as an error message. Each case gets its own block, on the line above it:

```tsootr
@derive(Error, Debug)
variant LoginError {
    @{ msg: "no user named {name}" }
    UnknownUser(name: Str),

    @{ msg: "wrong password" }
    WrongPassword,
}
```

The data (`name`) differs in each error value, while the attributes (`msg`) are the same for every value of the case. Each derive defines the attributes it reads: see [designing error types](08-errors.md#data-and-attributes) for the error derives, and [15](15-metaprogramming.md#attributes) for how a derive declares its own.

## Methods with `impl`

```tsootr
# import std/math;
impl Shape {
    fn area(self) -> Float {
        match self {
            Circle(r)  => math.PI * r * r,
            Rect(w, h) => w * h,
            Point      => 0.0,
        }
    }

    fn scale(mut self, k: Float) -> () {
        match &self {
            Circle(mut r)        => r *= k,
            Rect(mut w, mut h) => { w *= k; h *= k }
            Point                  => {}
        }
    }
}
```

> A single-line block may hold several statements: `{ w *= k; h *= k }` (the last `;` is optional because the block's type is `()`).

- A type can have several `impl` blocks, but only **in the module that defines the type** (no monkey-patching). Trait implementations follow the orphan rule ([09](09-traits-and-generics.md#coherence)).
- Associated constants: `impl Shape { val UNIT: Shape = .Rect(w: 1.0, h: 1.0) }`.
- `Self` refers to the implementing type.

## Tuples

`(A, B, C)` is an anonymous product type. Tuples are plain if all their elements are plain. You access elements with `.0`, `.1` or by destructuring. Returning a tuple is the idiomatic way to return several values:

```tsootr
# val data = [3, 9, 1];
fn min_max(xs: List<Int>) -> Option<(Int, Int)> {
    val lo = xs.min() ?? return none;
    val hi = xs.max() ?? return none;
    some((lo, hi))
}

if min_max(data) is some((lo, hi)) { println("{lo}..{hi}") }
// Output: 1..9
```

## Type aliases

```tsootr
# import std/net/http.{Request, Response};
type Headers = Map<Str, List<Str>>;
type Handler = fn(Request) -> Response;
```

An alias is not a new type (use a newtype for that).

## Fixed-size arrays

`[T; N]` is an inline array of `N` elements. It is plain if `T` is plain. It is useful for small buffers, hashes and keys:

```tsootr
# import std/crypto.{sha256};
# val data = "hello".to_bytes();
val digest: [UInt8; 32] = sha256(data).to_bytes().array(0);
```

## Memory layout

Field order and padding are chosen by the compiler (fields may be reordered to reduce size). Variants use the smallest discriminant that fits, and niches are used where possible (`Option<SinglePtr<T>>` is the size of one pointer internally). User code never observes addresses.

Two attributes fix the layout of a struct, for data whose bytes are defined by something else (a file format, GPU memory, the operating system):

| Attribute | Layout |
|---|---|
| `@repr(C)` | fields in declaration order; each field starts at a multiple of its alignment (the size of a number, the alignment of the element for an array, the largest field alignment for a struct), and the size is rounded up to a multiple of the largest alignment. A C compiler does the same, so the layout matches the structs of the operating system and of drivers |
| `@repr(packed)` | fields in declaration order with no padding at all. For byte-exact formats: the blocks of quantized model weights ([gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#compressed-weights-qtensor)), headers of binary files |

Both are allowed only on structs whose fields have a fixed layout themselves: numbers, `Bool`, `Char`, arrays of these, and other structs with one of the attributes. Both can be combined with `@derive(Plain)`. Seeing a buffer of bytes as a buffer of structs (`Buffer.view<U>`, [gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#buffers)) requires a number type or a struct with one of these attributes, because the bytes must mean the same thing on every target. A field of a packed struct may sit at an unaligned position; reading it copies it out, which costs nothing on current processors.

## Design rationale

- **Literal construction + validating functions** instead of constructors: one obvious way to create a value. Invariants live in a normal function that can fail with a typed error.
- **The package is the border**: the modules of one package are written by the same people, who can change both sides at once. Hiding a field from them costs words and protects little. Another package can't be changed in this way, so that is where `readonly` and `opaque` count.
- **One word for the whole struct**: a struct with public and private fields side by side is hard to read, and its users have to look at each field. `readonly` and `opaque` say it once, for named and positional fields alike.
- **Explicit derives**: whether a type can be compared, hashed, serialised or copied is visible in its declaration, which matters for API stability.
- **No inheritance**: shared behaviour goes in traits, shared data in embedded fields (composition).
