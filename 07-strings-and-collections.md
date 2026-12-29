# 7. Strings and collections

Almost every program handles text and groups of values: the lines of a file, the users of a team, prices by product. This chapter introduces the text type `Str` and the three everyday collections, `List`, `Map` and `Set`, and shows how to go through their contents with iterators.

Every standard collection is a **value type** ([06](06-memory.md)). Copying is cheap, and explicit (`.copy()`) for all but `Str`, because the copy shares the original's memory until one of them changes (*copy-on-write*), and changing a copy never affects the original.

Many operations in this chapter return an `Option`: `Option<Int>` is either `some(n)`, a value, or `none`, no value. `s.find("x")` returns `none` when the text doesn't contain `"x"`. Write `x ?? default` to use a default when there is no value; [chapter 8](08-errors.md#optionals-optiont) covers `Option` fully.

## `Str`

Full API: [std/str](https://github.com/tsootr/lang/blob/main/docs/std/str.md).

`Str` is an immutable-by-default, growable, **UTF-8** string.

```tsootr
mut s = "Hello";
s += ", world";                  // s must be `mut`
println(s.len());                // length in bytes
println(s.chars().count());      // Unicode scalar values
println(s.to_upper());
// Output:
// 12
// 12
// HELLO, WORLD
```

### Indexing and slicing

Strings can't be indexed by integer (`s[3]` is a compile error): a byte index into UTF-8 text is almost always a bug. Use these instead:

| Need | API |
|---|---|
| Iterate characters | `s.chars()` |
| Iterate bytes | `s.bytes()` |
| Iterate grapheme clusters | `s.graphemes()` (std/unicode) |
| Substring by byte range | `s.slice(a..b)` → `Str` (panics off a char boundary), `s.get(a..b)` → `Option<Str>` |
| Find | `s.find("x")` → `Option<Int>` (byte offset) |
| Prefix/suffix | `s.starts_with`, `s.strip_prefix("v")` → `Option<Str>` |
| Split | `s.split(",")`, `s.lines()`, `s.split_once("=")` → `Option<(Str, Str)>` |

`s.slice(...)` returns an owned `Str` that **shares the buffer** of `s` (no copy). It is a value and can be stored anywhere. This replaces borrowed `&str` slices without lifetimes.

### Building strings

```tsootr
# val rows = sample_rows();
# val items = sample_items();
val csv = rows.map(fn(r) => "{r.id},{r.name}").join("\n");

mut b = StrBuilder.with_capacity(4096);
for item in items { b.write("{item.sku}: {item.qty}\n"); }
val report = b.finish();
```

### Bytes

`Bytes` is the binary counterpart of `Str`: an immutable, shareable byte buffer, copy-on-write, sliceable without copying. Network and file APIs use `Bytes`. Conversions: `Str.from_utf8(bytes) -> Str fails Utf8Error` and `s.to_bytes()`.

## `List<T>`

Full API: [std/list](https://github.com/tsootr/lang/blob/main/docs/std/list.md).

A growable, contiguous array.

```tsootr
mut xs = [3, 1, 2];              // List<Int>
xs.push(4);
xs.sort();
val first = xs[0];               // panics if out of bounds
val maybe = xs.get(10);          // Option<Int>
val last = xs.last();            // Option<Int>
_ = xs.remove(at: 1);            // returns the removed item
xs.insert(0, at: 0);
xs.retain(fn(x) => x % 2 == 0);
val empty: List<Str> = [];
val zeros = List.filled(0, len: 100);
```

Ranges and slicing: `xs[1..3]` is a new `List` with copies of the items at 1 and 2, and so is `xs.slice(1..3)`. The start or the end can be left out: `xs[1..]`, `xs[..3]`. To change items, use the list itself: `xs[1] = 5`.

## `Map<K, V>`

Full API: [std/map](https://github.com/tsootr/lang/blob/main/docs/std/map.md).

A hash map with **insertion-order iteration**, so that output, tests and JSON stay deterministic.

```tsootr
mut ages: Map<Str, Int> = ["ada": 36, "alan": 41];
ages["grace"] = 85;              // insert or replace
val a = ages["ada"];             // Option<Int>: a missing key is not a bug
val b = ages["bob"] ?? 0;        // handle absence like any other Option
_ = ages.remove("alan");         // returns the removed value, if any
ages.update("ada", fn(mut v) => v += 1);     // changes the value in place
ages.or_insert("bob", 0);                    // only if the key is missing

for (name, age) in ages { println("{name} is {age}") }
val empty: Map<Str, Int> = [:];
// Output:
// ada is 37
// grace is 85
// bob is 0
```

**Why lists and maps differ.** `xs[i]` panics when the index is out of bounds, because an index is computed by your own code, and a wrong one is a bug. `map[k]` returns `Option<V>`, because keys usually come from outside (request parameters, JSON, user input), so a missing one is normal data. In a service, that data must never crash the process. `xs.get(i)` gives the `Option` form for lists. Assignment (`ages["grace"] = 85`) and in-place changes with `update` are unaffected.

Looking at one value doesn't copy it, and `&` changes it in place:

```tsootr
fn main() -> () {
    mut teams = ["red": ["Ada"], "blue": ["Alan"]];
    if &teams["red"] is some(mut members) { members.push("Grace"); }
    if teams["red"] is some(members) { println(members); }
}
// Output: [Ada, Grace]
```

`K` must implement `Hash + Eq`. The default hash function is randomised per process, so an attacker can't craft keys that all land in the same slot to slow the map down (a *hash-flooding* attack). `SortedMap<K, V>` (B-tree) offers ordered keys and range queries.

## `Set<T>`

Full API: [std/set](https://github.com/tsootr/lang/blob/main/docs/std/set.md).

```tsootr
# val other: Set<Str> = Set.of(["api", "rest"]);
mut tags: Set<Str> = Set.of(["web", "api"]);
_ = tags.insert("http");         // `false` if it was already there
if tags.contains("api") { println("tagged api") }
val common = tags.intersection(other);
// Output: tagged api
```

Insertion-ordered, like `Map`. `SortedSet<T>` is also available.

## Other collections (`std/collections`)

Full API: [std/collections](https://github.com/tsootr/lang/blob/main/docs/std/collections.md).

`Deque<T>`, `PriorityQueue<T>`, `SortedMap`, `SortedSet`, `LruCache<K, V>`, `Arena<T>` + `Id<T>` ([06](06-memory.md#prefer-arenas-for-graphs)), `BitSet`, `SmallList<T, N>` (inline storage for up to N elements).

## Iteration and iterators

Full API: [std/iter](https://github.com/tsootr/lang/blob/main/docs/std/iter.md).

There are two layers:

**1. Eager methods on collections**, for the common case. They return new collections:

```tsootr
# val users = sample_users();
# val orders = sample_orders();
# val results = sample_results();
val active_emails = users.filter(fn(u) => u.active).map(fn(u) => u.email);
val total = orders.sum_by(fn(o) => o.amount);
val by_status = orders.group_by(fn(o) => o.status);    // Map<Status, List<Order>>
val (good, bad) = results.partition(fn(r) => r.is_ok());
```

**2. Lazy iterators** via `.iter()`, which avoid intermediate allocations in hot paths:

```tsootr
# val lines = ["first", "# a comment", "", "second"];
val n = lines.iter()
    .map(fn(l) => l.trim())
    .filter(fn(l) => !l.is_empty() && !l.starts_with("#"))
    .take(100)
    .count();
```

An iterator **borrows** its source, so like every borrow it is **second-class**: you can chain and consume it in place, but you can't store it in a struct or return it. To keep the results, call `.collect()` (or `.to_list()`, `.to_map()`, `.to_set()`).

To make a type iterable, implement `Iterable` (returns an iterator) or `Iterator` directly:

```tsootr
struct Countdown { n: Int }

impl Iterator for Countdown {
    type Item = Int;
    fn next(mut self) -> Option<Int> {
        if self.n == 0 { return none }
        self.n -= 1;
        self.n + 1
    }
}

for i in (Countdown { n: 3 }) { println(i) }  // parentheses: a struct literal in a `for` head
// Output:
// 3
// 2
// 1
```

Generators that *own* their state (like `Countdown`) are ordinary values and can be stored and returned freely.

> **Open question:** `gen fn` generator syntax (`yield` values from a function body) would make writing owning iterators easier. Deferred to a later draft.

## Performance notes

- `List.with_capacity(n)`, `Map.with_capacity(n)` and `StrBuilder.with_capacity(n)` pre-allocate.
- `for x in own list` moves elements out without copying.
- `xs.copy()` is O(1). The first mutation of either copy pays for one real copy, and only if both copies are still alive.
- Small-string optimisation: strings up to 23 bytes are stored inline.

## Design rationale

- **Value collections with COW** give the simplicity of "everything is a value" (as in Swift) without hidden O(n) costs on every assignment.
- **Insertion-ordered `Map`** removes a whole class of flaky tests and non-deterministic JSON output. The cost (a few percent) is worth it for service workloads.
- **No integer indexing of `Str`** prevents a classic Unicode bug, and owned shared slices replace `&str` without lifetimes.
