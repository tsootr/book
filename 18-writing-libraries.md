# 18. Writing libraries in Tsootr

A language is adopted for its libraries as much as for its syntax: a team picks the language in which the database driver, the payment client, the image resizer and the PDF generator already exist. Tsootr's standard library therefore covers the building blocks of web development ([14](14-building-a-web-service.md)), and packages are easy to publish and to depend on ([10](10-modules-and-packages.md#packages)).

The rule behind both: **any library a web service needs can be written in Tsootr itself.** Nobody should have to write C to get a fast checksum, a compression codec, a cryptographic primitive or an image decoder. The standard library follows the rule: TLS, cryptography, compression, image codecs, JSON, binary messages and arbitrary-precision math are all written in Tsootr.

Code written this way keeps every guarantee of the language: no raw pointers, no null, no data races, no use-after-free. A bug in a parser written in Tsootr produces an error or a panic, never memory corruption that an attacker can exploit. That matters most for exactly the code that libraries contain: parsers and decoders that read untrusted input.

This chapter lists the tools that make low-level code both safe and fast, and ends with a complete example. Calling C code is possible, but kept for one case: closed, binary-only vendor SDKs ([when C is still needed](#when-c-is-still-needed)).


> The exact rules of this chapter are in the reference: [expressions](https://github.com/tsootr/lang/blob/main/docs/reference/expressions.md#indexing) (bounds checks). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Integers of every width

Binary formats and algorithms need exact control over numbers:

- **Every width.** `Int8` … `Int128`, `UInt8` (`Byte`) … `UInt128` ([built-in types](https://github.com/tsootr/lang/blob/main/docs/reference/built-in-types.md#overview)). 128-bit integers hold the product of two 64-bit numbers, which hashing and arithmetic on large numbers need constantly.
- **Overflow on purpose.** Ordinary arithmetic panics on overflow ([02](02-basics.md#arithmetic-and-overflow)). Hash functions and checksums *want* numbers to wrap around: they write `a +% b`, `a *% b`, or `wrapping_add`. The intent is visible, and an accidental overflow elsewhere is still caught.
- **Full products.** `a.mul_wide(b)` gives the complete double-width product as two halves.
- **Bits.** The operators `&`, `|`, `^`, `~`, `<<` and `>>` ([operators](https://github.com/tsootr/lang/blob/main/docs/reference/operators.md#logic-and-bits)), and the methods `rotate_left`, `rotate_right`, `count_ones`, `leading_zeros`, `trailing_zeros`, `swap_bytes`. They compile to single processor instructions.
- **Byte order.** `to_le_bytes`, `from_be_bytes`… convert between a number and its bytes, lowest byte first (little-endian) or highest byte first (big-endian).

The complete tables are in [std/math](https://github.com/tsootr/lang/blob/main/docs/std/math.md#integers).

## Reading and writing binary data

`Bytes` is the type of every file and network buffer ([str](https://github.com/tsootr/lang/blob/main/docs/std/str.md#bytes-and-bytesbuilder)). Slicing it shares the buffer without copying, and it has methods to read numbers at a position:

```tsootr
/// The header of a PNG image chunk: 4 bytes of length (big-endian), 4 bytes of type.
fn chunk_header(b: Bytes, at: Int) -> (Int, Bytes) fails FormatError {
    guard at + 8 <= b.len() else { fail .Truncated(at); }
    val len = Int(b.u32_be(at));          // no second bounds check: covered by the guard
    (len, b.slice(at + 4..at + 8))
}
```

| Need | Use |
|---|---|
| read a number at a position | `b.u16_le(at)`, `b.u32_be(at)`, `b.u64_le(at)`, `b.f64_le(at)`… (panic if out of bounds), `b.try_u32_le(at)` (`Option`) |
| append a number | `builder.put_u32_le(x)`, `put_u64_be(x)`… on `BytesBuilder` |
| a fixed number of bytes as a value | `val nonce: [Byte; 12] = b.array(at);` |
| process fixed-size blocks | `b.chunks_exact(64)`, then `remainder()` for the rest |
| stream from a file or socket | `Reader`/`Writer` ([io](https://github.com/tsootr/lang/blob/main/docs/std/io.md)) |

## Tables built at compile time

Many algorithms use precomputed tables: checksums, hashes, character classes, Huffman codes. In Tsootr, the table is computed by ordinary code that runs **during compilation** and is stored in the program as a constant ([15](15-metaprogramming.md#comptime-evaluation)):

```tsootr
val CRC_TABLE: [UInt32; 256] = comptime make_crc_table();
```

`[T; N]` is a fixed-size array stored inline, without a heap allocation ([05](05-structs-and-enums.md#fixed-size-arrays)). There is no generated source file and no build script.

## Bounds checks

Every index is checked: `xs[i]` panics when `i` is out of range, instead of reading the memory next to the list. A check costs a comparison and a branch. In a hot loop that can matter, so the compiler **guarantees** that it removes the check in these cases, and only then:

1. **Iterators and `for` over a collection:** `for x in xs`, `for chunk in b.chunks_exact(n)`, `xs.iter().map(…)`.
2. **A range loop bounded by the length:** `for i in 0..xs.len() { xs[i] }`, when `xs` isn't changed in the loop.
3. **A constant index into a fixed-size array:** `digest[3]` on a `[Byte; 32]` is checked at compile time.
4. **An index whose range is known from its type or a mask:** a `Byte` index into a `[T; 256]`, `table[x & 255]`, `table[x >> 24]` on a `UInt32` into a `[T; 256]`.
5. **Accesses covered by an earlier test:** after `guard at + 8 <= b.len() else { … }` or `assert(at + 8 <= b.len())`, the reads `b.u32_be(at)` and `b.u32_be(at + 4)` are not checked again.
6. **Inside a chunk of `chunks_exact(n)`:** reads at constant positions below `n`.

`tsootr build --report=bounds` lists every check that remains inside a loop, with its line, so you can restructure the code (usually by adding one `guard` before the loop) when a benchmark shows it matters. The checks are never turned off: there is no unchecked index.

## Vector instructions (SIMD)

A processor can add, compare or shuffle several numbers with one instruction: 32 bytes compared at once, 8 floats added at once. `std/simd` gives a portable vector type, `Simd<T, N>`, that compiles to those instructions on every target and to plain loops where they don't exist. `@multiversion` compiles a function for several processor generations and picks the best one at startup. See [std/simd](https://github.com/tsootr/lang/blob/main/docs/std/simd.md).

```tsootr fragment
val newline = U8x32.splat(b'\n');
count += U8x32.load(chunk, 0).lanes_eq(newline).count();      // 32 bytes per step
```

## GPU kernels

Work that is massively parallel (matrix products, image filters, model inference) runs on the GPU. Kernels are written in a subset of Tsootr and compiled to every GPU family, so a library that needs a GPU still needs no other language ([19](19-gpu-programming.md)).

## Constant-time code

Code that handles secrets must not take more or less time depending on the secret, or an attacker who measures response times can recover it. Ordinary comparisons stop at the first difference and ordinary branches take different paths. `std/crypto/ct` provides comparisons and selections that the compiler guarantees to compile without branches or secret-dependent memory accesses, and the `@secret` attribute with the `secret-branch` lint catches a secret used in an `if` by accident. See [crypto](https://github.com/tsootr/lang/blob/main/docs/std/crypto.md#constant-time-operations).

## CPU-heavy work

- A long computation doesn't freeze a server: the runtime pauses a task at loop iterations and function calls to let other requests run ([13](13-concurrency.md#design-rationale)), so a library needs no special "blocking" marker for computing.
- `parallel for` spreads independent iterations over all processor cores ([13](13-concurrency.md#data-parallelism-parallel-for)). A library can offer a parallel variant (`resize_all`) next to the sequential one.
- `@inline`, `@cold` and `[build] release.lto` tune the generated code ([15](15-metaprogramming.md#attributes), [10](10-modules-and-packages.md#packages)).

## Proving a library correct and fast

Low-level code needs more tests than ordinary code, and Tsootr's test tools ([11](11-testing.md)) cover each kind:

| Test | What it proves |
|---|---|
| known values | the result matches published test vectors (a standard's appendix, another implementation's output) |
| property test (`for (x: T) in any`) | the fast version gives the same result as a simple, obviously correct version on random input |
| fuzzing (`fuzz`) | no input, however malformed, makes the parser panic |
| benchmark (`bench`) | the speed per iteration, compared with a saved baseline to catch regressions |
| `tsootr test --cpu=all` | every `@multiversion` version gives the same results |

## Publishing

A library is a package: a directory with a `tsootr.toml`, a version and a license ([10](10-modules-and-packages.md#packages)). Others depend on it by its path (`github.com/acme/crc32c`). Doc comments with examples become both the documentation and tests ([11](11-testing.md#doc-tests)). `tsootr audit` shows users which capabilities the library needs: a checksum library that needs none is visibly unable to touch the network or the disk ([12](12-capabilities.md#capabilities-in-signatures-as-documentation)).

## When C is still needed

Only when the code doesn't exist as source: a closed, binary-only SDK from a hardware or payment vendor. For that case, a package can declare `[interop] c = true` and bind C functions with `@extern` ([calling C](https://github.com/tsootr/lang/blob/main/docs/reference/calling-c.md)), with the types of [std/interop](https://github.com/tsootr/lang/blob/main/docs/std/interop.md) for text and objects of C. The rules confine C to that one package: application code can't use `@extern`, `tsootr audit` lists every interop package, and the declarations take only simple values. The example [gzip](https://github.com/tsootr/examples/tree/main/projects/gzip) is a small package of this kind. Everything that can be written in Tsootr should be, for the safety reasons above.

The standard library itself has no interop package. The parts that must talk to the kernel and to GPU drivers (the runtime, sockets and files, loading a GPU driver) are written in the **system layer**, a restricted form of Tsootr that only `std/` may use today, with addresses and calls into the operating system's libraries ([system layer](https://github.com/tsootr/lang/blob/main/docs/reference/system-layer.md)). Everything else in the standard library, including every codec, all cryptography, SIMD code and the GPU operations, is ordinary Tsootr with every check of the language.

## Worked example: CRC-32C

A CRC is a checksum: a 32-bit number computed from data, which changes if a single bit of the data changes. CRC-32C is used by storage systems and network protocols to detect corrupted data. The complete library, with all its tests, is [examples/libs/crc32c.tsr](https://github.com/tsootr/examples/blob/main/libs/crc32c.tsr). Its core:

```tsootr
val POLY: UInt32 = 0x82F6_3B78;

// Four tables of 256 entries, computed during compilation.
val TABLES: [[UInt32; 256]; 4] = comptime make_tables();

/// Continues a CRC with more data: `update(crc32c(a), b) == crc32c(a + b)`.
pub fn update(crc: UInt32, data: Bytes) -> UInt32 {
    mut c = ~crc;
    val full = data.len() - data.len() % 4;
    for block in data.slice(0..full).chunks_exact(4) {        // no bounds checks: rule 1
        c = c ^ block.u32_le(0);                                  // rule 6
        c = TABLES[3][Int(c & 0xFF)]                                  // rule 4
            ^ TABLES[2][Int((c >> 8) & 0xFF)]
            ^ TABLES[1][Int((c >> 16) & 0xFF)]
            ^ TABLES[0][Int(c >> 24)];
    }
    for b in data.slice(full..data.len()).iter() {             // the last 0 to 3 bytes
        c = TABLES[0][Int((c ^ UInt32(b)) & 0xFF)] ^ (c >> 8);
    }
    ~c
}

println("{update(0, b"123456789"):08x}");      // the standard check value
// Output: e3069283
```

- It processes 4 bytes per step, with four table lookups and no branch, instead of one byte per step.
- It uses no capability, so it can't do I/O, and the signatures show it.
- Its tests check the published values, compare it with a one-byte-at-a-time version on random input, and measure its speed.

## Design rationale

- **Safe low-level features instead of an escape hatch.** Many languages let library authors switch off safety in marked blocks for speed. Experience shows that those blocks are where the memory-corruption vulnerabilities concentrate, and that most of them exist for a few recurring needs: reading numbers from bytes, skipping bounds checks in loops, vector instructions, precomputed tables. Tsootr provides each of those as a safe feature with a guaranteed cost instead.
- **Guaranteed, documented bounds-check removal.** An optimisation that "usually" happens can't be relied on. Listing the cases, and reporting the remaining checks, lets authors write fast code on purpose instead of by luck.
- **Not a systems language.** The [non-goals](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#non-goals) still hold: ordinary code has no manual memory layout and no pointer arithmetic. This chapter is about computation on bytes and numbers, which libraries for web services need, not about writing kernels or drivers.
- **C confined to packages that declare it.** A dependency tree where only named packages contain C is auditable; one where any package may contain it is not.
