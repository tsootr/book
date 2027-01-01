# 3. Control flow

In Tsootr, blocks, `if` and `match` are **expressions**: they produce a value. Loops are statements (except `loop` with `break value`).


> The exact rules of this chapter are in the reference: [expressions and control flow](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#expressions). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Blocks

A block `{ ... }` evaluates to its last expression. If it ends with a statement, its value is `()`.

```tsootr
val area = {
    val w = 3.0;
    val h = 4.0;
    w * h
};
println(area);
// Output: 12.0
```

## `if`

```tsootr
# val temp = 25;
# val n = 3;
if temp > 30 {
    println("hot")
} else if temp < 10 {
    println("cold")
} else {
    println("ok")
}

val label = if n == 1 { "item" } else { "items" };
// Output: ok
```

- The condition must be `Bool`. There is no truthiness.
- Braces are always required. There is no ternary operator: `if` is already an expression.
- When `if` is used as a value, both branches must have the same type, and `else` is mandatory.

### `is`: pattern tests

`expr is pattern` is a `Bool` expression that tests a value against a pattern. The examples use *optional* values: a value of type `Option<T>` is either `some(x)` (a value `x` is present) or `none` (no value). A map lookup such as `cache[id]` returns one, because the key may be missing ([08](08-errors.md#optionals-optiont)). Variables bound by the pattern are in scope wherever the test is known to be true: in the `if` branch, in the rest of an `and` chain, and after a `guard`.

```tsootr
# val cache: Map<Int, User> = [1: User { id: 1, name: "Ada", is_admin: true }];
# val id = 1;
# val shape = Shape.Circle(r: 2.0);
if cache[id] is some(user) {            // map lookup returns Option<User>
    greet(user)
} else {
    load(id)
}

if shape is .Circle(r) {          // refutable pattern
    println("radius {r}")
}

if cache[id] is some(u) && u.is_admin {      // bindings flow through `&&`
    println("{u.name} is an admin")
}
// Output:
// hello Ada
// radius 2.0
// Ada is an admin
```

### `guard`: early exit

```tsootr
fn handle(req: Request) -> Response {
    guard req.header("Authorization") is some(token) else {
        return Response.status(Status.Unauthorized)
    }
    // `token` is in scope from here on
    Response.text(Status.Ok, "signed in with {token.len()}-character token")
}
```

The `else` block of `guard` must leave the current block, by `return`, `fail`, `break`, `continue` or `panic` (it must not fall through to the code after the `guard`). Use `guard` to keep the happy path unindented.

## `match`

`match` compares a value against patterns. It must be **exhaustive**: the compiler rejects a missing case and names it.

```tsootr
enum Payment {
    Card(last4: Str, brand: Brand),
    Transfer(iban: Str),
    Cash,
}

fn describe(p: Payment) -> Str {
    match p {
        Card(last4, brand) => "{brand} card ending in {last4}",
        Transfer(iban)     => "bank transfer from {iban.mask()}",
        Cash               => "cash",
    }
}
```

- Variant names in patterns resolve against the scrutinee's type, so there is no `Payment.` prefix.
- Arms are separated by commas. An arm body is a single expression or a `{ block }`, and the comma is optional after a block.
- There is no fallthrough.

### Patterns

| Pattern | Example |
|---|---|
| Literal | `0`, `"GET"`, `'a'`, `true` |
| Range | `1..=9`, `'a'..='z'` |
| Binding | `x` |
| Wildcard | `_` |
| Variant | `Card(last4, _)`, `Card(brand: .Visa, ..)` |
| Struct | `User { name, age: 18..=25, .. }` |
| Tuple | `(0, y)` |
| List | `[]`, `[first, ..]`, `[.., last]`, `[a, b]` |
| Optional | `none`, `some(x)` |
| Result value | `ok(v)`, `err(e)`, `err(.NotFound)` (for `Result<T, E>` values; failing calls are handled with `catch`) |
| Alternatives | `"GET" \| "HEAD"` |
| Guard | `n if n > 100` |
| Binding with sub-pattern | `p @ Point { x: 0, .. }` |

```tsootr
fn classify(status: Int) -> Str {
    match status {
        200..=299         => "success",
        301 | 302 | 307   => "redirect",
        404               => "not found",
        s if s >= 500     => "server error ({s})",
        _                 => "other",
    }
}

fn route(req: Request) -> Response {
    val segments = (req.path().strip_prefix("/") ?? "").split("/");
    match (req.method(), segments) {
        (.Get,  ["users"])         => list_users(),
        (.Get,  ["users", id])     => get_user(id),
        (.Post, ["users"])         => create_user(req),
        _                          => not_found(),
    }
}

println(classify(503));
// Output: server error (503)
```

### Matching without consuming

Matching borrows the scrutinee by default: bindings are read-only views. Use `match &x` to bind `mut` projections, or match on a value at its last use (owned) to move parts out:

```tsootr
# mut order = sample_order();
match &order.state {
    Pending(mut retries) => retries += 1,
    _ => {}
}
```

The same `&` works with `is`, which is shorter when only one case matters. After a `guard`, the name stays usable to the end of the block:

```tsootr
struct Cart { items: List<Str>, coupon: Option<Str> }

fn shout(mut c: Cart) -> Bool {
    guard &c.coupon is some(mut code) else { return false; }
    code += "!";                  // changes `c.coupon`
    true
}

fn main() -> () {
    mut cart = Cart { items: ["tea"], coupon: some("SPRING") };
    println("{shout(&cart)} {cart.coupon ?? "none"}")
}
// Output: true SPRING!
```

## Loops

### `for`

```tsootr
# val map = ["a": 1];
# val names = ["Ada", "Grace"];
# mut prices = [10.0, 20.0];
for x in [1, 2, 3] { println(x) }
for i in 0..10 { }                // 0 to 9
for i in 0..=10 { }               // 0 to 10
for i in (0..10).step_by(2) { }   // 0, 2, 4, 6, 8
for (key, value) in map { }
for i, name in names.enumerate() { }
for mut price in prices { price *= 1.2 }   // mutate in place (prices must be `mut`)
// Output:
// 1
// 2
// 3
```

Loop variables can't be reassigned. `for x in coll` borrows `coll` read-only for the whole loop. Mutating `coll` inside the loop is a compile error (law of exclusivity, see [06](06-memory.md#the-law-of-exclusivity)). `for mut` borrows it exclusively, one element at a time.

`for x in own coll` consumes the collection and moves each element out.

A loop also consumes an iterator, such as a range that you keep in a variable. Write `for n in r.copy()` to use `r` again.

### `while`

```tsootr
# mut retries = 0;
# mut done = false;
# mut queue: Deque<Int> = Deque.new();
while retries < 3 && !done {
    done = attempt();
    retries += 1;
}

while queue.pop_front() is some(job) {      // loops while the optional is some
    process(job)
}
```

### `break` and `continue`

Two statements change the normal flow of a loop:

- **`break`** ends the loop immediately. The program continues with the first statement after the loop.
- **`continue`** skips the rest of the current pass through the loop body (one *iteration*) and starts the next one. In a `for` loop, that means moving on to the next element. In a `while` loop, it means checking the condition again.

```tsootr
for n in [3, 8, 5, -1, 7] {
    if n < 0 { break; }          // a negative number ends the loop: 7 is never looked at
    if n % 2 == 0 { continue; }  // an even number is skipped: go straight to the next one
    println(n);
}
println("done");
// Output:
// 3
// 5
// done
```

Output:

```
3
5
done
```

Step by step: `3` is printed. `8` is even, so `continue` skips the `println`. `5` is printed. `-1` is negative, so `break` leaves the loop. `7` is never reached, and the program continues after the loop with `println("done")`.

### `loop`

`loop { … }` repeats its body forever, until a `break` (or a `return`) leaves it. It is the loop to use when the exit condition is found in the middle of the body rather than at the start.

`break value` leaves the loop **and** gives it a value, so a `loop` can be used as an expression:

```tsootr
val port = loop {
    val p = rand.int(1024..65535);
    if is_free(p) { break p; }   // leave the loop; `port` gets the value of `p`
};
```

### Labels: leaving an outer loop

#### The problem

A loop can contain another loop. The one inside is the **inner** loop, and the one around it is the **outer** loop:

```tsootr fragment
for w in warehouses {             // outer loop: one pass per warehouse
    for item in order.items {     // inner loop: one pass per item, for the current warehouse
        ...
    }
}
```

`break` and `continue` always act on the loop they are **directly** inside. Written inside the inner loop, they act on the inner loop only. Sometimes that isn't what you need. When you find something in the inner loop, you may want to skip to the next *warehouse*, or stop searching altogether.

#### The solution: give the loop a name

A **label** is a name followed by `:`, written just before a loop. `break name` and `continue name` then act on the loop with that name, however deeply they are nested inside it. Labels work on `for`, `while` and `loop`.

```tsootr fragment
search: for w in warehouses {     // this loop is named `search`
    for item in order.items {
        ...
        continue search;          // next warehouse (not just next item)
        ...
        break search;             // leave both loops
    }
}
```

#### Example: `continue` on the outer loop

Find the first warehouse that has every item of an order in stock:

```tsootr
# val warehouses = sample_warehouses();
# val order = sample_order();
mut chosen: Option<WarehouseId> = none;
search: for w in warehouses {
    for item in order.items {
        if w.stock(item.sku) < item.qty {
            continue search;      // this warehouse is missing an item: try the next warehouse
        }
    }
    // We only get here when the inner loop checked every item without jumping away.
    chosen = w.id;
    break;                        // this `break` is directly inside `search`: stop searching
}
println("{chosen:?}");
// Output: some(WarehouseId(2))
```

Suppose warehouse A lacks the second item, and warehouse B has everything:

1. Warehouse A, first item: in stock, so the inner loop moves to the next item.
2. Warehouse A, second item: missing, so `continue search` abandons warehouse A, including its remaining items, and the outer loop moves to warehouse B.
3. Warehouse B: every item is in stock, so the inner loop finishes normally. `chosen` is set to B, and `break` ends the search.

With a plain `continue` instead of `continue search`, step 2 would only skip to warehouse A's *next item*. The inner loop would then finish, and warehouse A would be chosen even though an item was missing.

#### Example: `break` out of both loops

Run queued jobs batch by batch, but stop all work as soon as a deadline has passed:

```tsootr fragment
batches: for batch in queue.batches() {
    for job in batch.jobs {
        if Clock.now() > deadline {
            break batches;        // stop everything: no more jobs, no more batches
        }
        run(job);
    }
    batch.mark_done();            // skipped too when `break batches` runs
}
```

A plain `break` would only end the current batch. The outer loop would then mark it done (wrongly) and start the next batch, even though the deadline has passed.

#### Rules

- A label is written immediately before `for`, `while` or `loop`, followed by `:`. Its name follows the same rules as variable names.
- A label can only be used inside the loop it names. A nested loop can't reuse the name of a loop around it.
- A label doesn't reach across a function or closure boundary. A *closure*, written `fn(i) => …`, is a small function defined inside an expression ([04](04-functions.md#closures)). A closure passed to `for_each` is a separate function, so it can't `break` a loop around it:

  ```tsootr compile_fail E0215
  # val warehouses = sample_warehouses();
  search: for w in warehouses {
      w.stock_by_sku.values().for_each(fn(n) => if n == 0 { break search; });
      //                                                    ^^^^^^^^^^^^ error[E0215]: `break search` is inside a closure;
      //                                                                 a closure can't leave a loop outside it
  }
  ```

- `break name value` leaves a labeled `loop` and gives it a value, like `break value`.
- A label that no `break` or `continue` uses triggers the warning `unused-label`.

#### Do you need a label?

Often, moving the loops into a small function is clearer. There, `return` leaves both loops at once, and the result is the return value:

```tsootr
fn pick_warehouse(order: Order, warehouses: List<Warehouse>) -> Option<WarehouseId> {
    for w in warehouses {
        if order.items.all(fn(i) => w.stock(i.sku) >= i.qty) {   // `all` checks the closure for every item
            return w.id;          // leaves the loop and the function
        }
    }
    none                          // no warehouse had everything
}
```

Prefer the function when the search can be described in one sentence (it gets a name, and it can be tested on its own). Use a label when the loops read and change many local variables of the surrounding code, which would all have to be passed to a separate function.

## Early return

```tsootr
fn first_admin(users: List<User>) -> Option<User> {
    for u in users {
        if u.is_admin { return u.copy() }
    }
    none
}
```

`return` with no value returns `()`. For fallible functions, `fail e` returns an error (see [08](08-errors.md)).

## `defer` and `errdefer`

See [06 — Memory](06-memory.md#defer). They run on any exit from the enclosing block, including `break` and `continue`.

## Design rationale

- **Expressions instead of a ternary operator**: one construct (`if`) instead of two.
- **Exhaustive `match` with resolution by type**: adding a variant to an enum turns every place that needs updating into a compile error. That is ideal for refactoring, both by humans and by AI agents.
- **`guard`** (from Swift) keeps validation-heavy handler code flat.
- **No C-style `for(;;)`**: ranges and iterators cover every case, and they don't have off-by-one-prone mutable indices.
