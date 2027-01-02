# 13. Concurrency and parallelism

Tsootr's concurrency model fits in one sentence: **lightweight tasks, spawned inside a `scope`, that look like ordinary sequential code.**

- **Colorless.** A function that waits for the network is declared and called exactly like a function that adds numbers: no special keyword marks it, and any function can call any other. While it waits, only the current *task* (a lightweight unit of work, see below) is paused. The operating-system thread moves on to other tasks.
- **Structured.** `spawn` is only legal inside a `scope { }` block (or a construct built on one, like an HTTP server). A scope does not exit until all its tasks have finished, so a task can never outlive the variables it uses.
- **Cancellable.** When a task fails, its siblings are cancelled. Timeouts and deadlines are scopes too.
- **Race-free.** Values can't be aliased ([chapter 6](06-memory.md)), and the compiler checks every capture, so data races are compile errors.


> The exact rules of this chapter are in the reference: [concurrency](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#tasks). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Tasks and scopes

```tsootr
fn main() -> () {
    scope {
        spawn {
            sleep(100ms);
            println("task A")
        }
        spawn {
            println("task B")
        }
    }
    println("both done")
}
// Output:
// task B
// task A
// both done
```

`spawn expr` or `spawn { block }` starts a task and evaluates to a `Task<T, E>`, where `T` is the type of the expression and `E` its error set (`Never` if it can't fail). `task.join() -> T fails E` waits for it and returns its result, so a failing task is joined with `try` or `catch`. (`with Net` in the signature below declares that the function uses the network; capabilities are explained in [12](12-capabilities.md).)

```tsootr fragment
fn fetch_profile(id: UserId) -> Profile fails HttpError with Net {
    scope {
        val user   = spawn api.get_user(id);          // Task<User, HttpError>
        val orders = spawn api.get_orders(id);        // Task<List<Order>, HttpError>
        val recs   = spawn api.get_recommendations(id);

        Profile {
            user:   try user.join(),
            orders: try orders.join(),
            recs:   recs.join() catch [],            // optional: degrade gracefully
        }
    }
}
```

The three requests run concurrently. Nothing in the function's signature reveals that it runs work concurrently, and a caller does not need to know it.

A scope is an expression. Its value is its last expression, like any block.

### Rules

- `spawn` must be written inside a `scope` block, or inside a function that receives a `Spawner` (see [Passing a scope down](#passing-a-scope-down)). There is no exception, not even in `main`: no function has an implicit scope. The body of a task has none either: a task that starts others names the scope, or opens a new one.

  ```tsootr compile_fail E0903
  # fn report_forever() -> () {}
  fn main() -> () {
      spawn report_forever();
      // ^^^^^ error[E0903]: `spawn` outside a `scope`
      //       = help: wrap the tasks in `scope { ... }`
  }
  ```

  The same program with the task inside a scope:

  ```tsootr fragment
  fn main() -> () fails Error {
      scope {
          spawn metrics.report_forever();
          try server.serve(routes);
      }
  }
  ```
- At the closing brace, the scope **joins** all tasks that were not joined explicitly.
- A `Task<T, E>` handle cannot leave its scope. It is a second-class value, like a borrow.
- Dropping a `Task` handle without joining it is allowed, and the scope still waits for the task.

## Captures: what tasks can see

A task body can use variables from the enclosing function. The compiler infers how each one is captured, using the same conventions as function parameters:

| Use inside the task | Capture | Requirement |
|---|---|---|
| Only read | **shared borrow** | value is not mutated by anyone while the scope runs |
| Mutated (`x.push(..)`, `x += 1`) | **exclusive borrow** | no other task (or the parent) touches `x` while the scope runs |
| Moved (`own`, returned) | **move** | last use of `x` in the parent |

Borrowing from the parent is safe because the scope outlives every task in it: no task can still be running when the borrowed variable disappears. A variable declared *inside* the scope may disappear earlier, so a task never borrows it: small values such as an `Int` are copied, and others move into the task.

```tsootr fragment
fn word_counts(docs: List<Str>) -> Map<Str, Int> {
    mut a: Map<Str, Int> = [:];
    mut b: Map<Str, Int> = [:];
    val (left, right) = docs.halves();
    scope {
        spawn count_into(&a, left);     // exclusive borrow of `a`
        spawn count_into(&b, right)    // exclusive borrow of `b`
    }
    a.merge(b, fn(x, y) => x + y);
    a
}
```

```tsootr compile_fail E0901
mut total = 0;
scope {
    spawn { total += 1 }
    spawn { total += 1 }     // error[E0901]: `total` is mutated by two tasks in the same scope
}                            //   help: use `Atomic<Int>`, a channel, or return values with `join()`
```

The idiomatic fix is usually to **return values** instead of sharing state:

```tsootr
# fn count(xs: List<Int>) -> Int => xs.len();
# val part1 = [4, 8];
# val part2 = [15];
val totals = scope {
    val t1 = spawn count(part1);
    val t2 = spawn count(part2);
    t1.join() + t2.join()
};
println(totals);
// Output: 3
```

### `Send`

A value **crosses into another task** when a task uses it: it is captured by a `spawn` body, passed to a function started with `spawn`, sent through a channel, or returned from a task through `join()`. Such a value must be `Send`, which means "safe to use from another task".

You almost never think about it, because almost every type is `Send` automatically: numbers, strings, lists, maps, your own structs and variants, `SyncSharedPtr`, `Mutex`, channels. The compiler works it out from the fields: a struct is `Send` when all its fields are.

```tsootr fragment
struct Order { id: Int, items: List<Str> }       // Send: every field is Send

val order = Order { id: 1, items: ["book"] };
val config = SyncSharedPtr.new(load_config());              // SyncSharedPtr: shared, read-only, Send

scope {
    spawn ship(order);                           // OK: `order` moves into the task
    spawn audit(config);                         // OK: `config` is shared between tasks
}
```

The exceptions are the types built for sharing **inside one task only**: `SharedPtr<T>`, its handle `WeakPtr<T>`, and `CheckedPtr<T>`, plus any type that contains one of them. They keep their bookkeeping (a reference count, or a "currently borrowed" flag) without any protection against two tasks updating it at the same moment. That makes them fast, but only correct when a single task uses them. The compiler therefore refuses to let them cross:

```tsootr compile_fail E0902
# struct Cache {}
# fn refresh(c: SharedPtr<Cache>) -> () {}
val cache = SharedPtr.new(Cache {});                    // SharedPtr: shared within this task only
scope {
    spawn refresh(cache);
    //            ^^^^^ error[E0902]: `SharedPtr<Cache>` can't be sent to another task
    //                  = note: `SharedPtr` counts its owners without synchronisation
    //                  = help: use `SyncSharedPtr<Cache>` to share it between tasks
}
```

The fix is to use the version made for several tasks:

| Single task only (not `Send`) | Across tasks (`Send`) |
|---|---|
| `SharedPtr<T>` (shared, read-only) | `SyncSharedPtr<T>` |
| `SharedPtr<CheckedPtr<T>>` (shared, mutable) | `SyncSharedPtr<Mutex<T>>`, `SyncSharedPtr<RwLock<T>>` |
| `SharedPtr<CheckedPtr<Int>>` used as a counter | `SyncSharedPtr<Atomic<Int>>` |

```tsootr fragment
val cache = SyncSharedPtr.new(Cache.new());                // SyncSharedPtr: shared between tasks
val hits = SyncSharedPtr.new(Atomic<Int>.new(0));          // a counter every task can increment

scope {
    for url in urls {
        spawn {
            refresh(cache, url);                 // OK: SyncSharedPtr is Send
            hits.add(1);                         // OK: Atomic updates are safe across tasks
        }
    }
}
println("{hits.load()} pages refreshed");
```

A struct that holds a `SharedPtr` is not `Send` either, and the error names the field responsible:

```tsootr compile_fail E0902
# struct User { name: Str }
# fn handle(s: Session) -> () {}
# val current_user = User { name: "Ada" };
struct Session { user: SharedPtr<User> }
val s = Session { user: SharedPtr.new(current_user) };
scope {
    spawn handle(s);
    //           ^ error[E0902]: `Session` can't be sent to another task
    //             = note: field `user` has type `SharedPtr<User>`, which is not `Send`
    //             = help: change the field to `SyncSharedPtr<User>`
}
```

#### Functions and tasks

A stored function can be used by several tasks, for example a request handler:

```tsootr
struct Router { greet: fn(Str) -> Str }

fn answer(router: Router, name: Str) -> Str => router.greet(name);

fn main() -> () {
    val greeting = "Hello";
    val router = Router { greet: fn(name) => "{greeting}, {name}!" };
    val answers = scope {
        val a = spawn answer(router, "Ada");
        val b = spawn answer(router, "Grace");
        [a.join(), b.join()]
    };
    println(answers);
}
// Output: [Hello, Ada!, Hello, Grace!]
```

A function type such as `fn(Str) -> Str` doesn't show what a closure captured. So the compiler checks it earlier, where the closure becomes a value that is kept: everything it captured has to be `Send`.

```tsootr compile_fail E0902
struct Button { on_click: fn() -> Int }

fn main() -> () {
    val clicks = SharedPtr.new(CheckedPtr.new(0));
    val b = Button { on_click: fn() => clicks.replace(1) };
    //                                 ^^^^^^ error[E0902]: this closure can't be kept: it captured `clicks`
}
```

A closure that isn't kept may capture anything. `xs.map(fn(x) => …)` works with a `SharedPtr`, and so does a closure in a local variable. For the same reason, a function that uses a parameter `f: fn() -> Int` in a task has to declare it `own`: without `own`, the caller may pass a closure that holds a `SharedPtr`.

Tsootr needs only this one rule for tasks. A second rule about *sharing* a value between tasks is unnecessary, because the [law of exclusivity](06-memory.md#the-law-of-exclusivity) already guarantees that a value is never changed by one task while another can see it.

## Errors and cancellation

A scope is a **failure domain**:

1. If a task fails and nobody joins it, or if a task **panics**, the scope cancels all its other tasks. A `join()` counts when it is a statement of the scope's own block, not inside an `if` or a loop.
2. Once every task has stopped, the scope re-raises the first failure: errors propagate like `try`, and panics continue unwinding.

```tsootr fragment
fn sync_all(accounts: List<Account>) -> () fails SyncError with Net {
    scope {
        for acc in accounts {
            spawn sync(acc)             // an unhandled error cancels the others
                                        // and is re-raised by the scope
        }
    }
}
```

**Cancellation is cooperative.** A cancelled task stops at its next *suspension point*: any blocking I/O, `sleep`, channel operation, `join`, lock acquisition or explicit `check_cancel()`. A CPU-bound loop should call `check_cancel()` now and then. The task then unwinds as after a panic: `defer` and `Drop` run, so connections are closed and transactions rolled back. No `catch` sees a cancellation.

To make a scope tolerate failures, handle them inside the task:

```tsootr fragment
scope {
    for url in urls {
        spawn {
            fetch(url) catch e { log.warn("skip {url}: {e}") }
        }
    }
}
```

A panic is a bug and can't be caught with `catch`. To keep one buggy job from cancelling the others, run it with `isolate(fn() => …)`, which turns a panic into an `err(TaskPanicked)` value ([16](16-contracts.md#handling-violations)).

### Timeouts and deadlines

```tsootr fragment
val user = timeout(2s) {
    try api.get_user(id)
} catch {
    TimedOut { after } => return Response.status(Status.GatewayTimeout),
    e => return Response.status(Status.BadGateway),
};
```

`timeout(d) { ... }` is a scope with a deadline. When the deadline passes, everything inside it is cancelled, and the expression fails with `TimedOut`. It needs the capability `Clock`, like `sleep`. It also fails with whatever the block fails with: `try` in the block ends the block, not the function around it. Deadlines nest: an inner timeout can't extend an outer one. Every HTTP request handler runs inside a scope that carries the request's deadline, so all downstream calls inherit it automatically.

### Racing

```tsootr fragment
val fastest = race {
    spawn replica_a.query(q);
    spawn replica_b.query(q)
};   // the first successful result wins, the losers are cancelled
```

## Channels

Channels are typed and bounded by default, and they come as `Sender<T>` / `Receiver<T>` pairs.

```tsootr
fn pipeline(lines: List<Str>) -> Int {
    val (tx, rx) = channel<Str>(capacity: 64);
    scope {
        spawn {
            for line in lines { tx.send(line) catch {} }    // suspends when the buffer is full
            tx.close()
        }
        spawn {
            mut n = 0;
            for line in rx { n += line.len() }     // iteration ends on close
            n
        }.join()
    }
}

println(pipeline(["ab", "cde"]));
// Output: 5
```

- `send` suspends while the channel is full and fails with `Closed`, which you may ignore with `tx.send(x) catch {}` when the receiver has gone away.
- `recv` returns `Option<T>` and yields `none` after close once the buffer is drained.
- `Sender` implements `Copy` (cloning a handle for multi-producer). `Receiver` does not (single consumer). For fan-out, use `broadcast<T>()` or a `WorkQueue<T>` of `std/sync`.
- Dropping the last `Sender` closes the channel.
- `channel<T>(capacity: 0)` is a rendezvous channel. Every channel has a limit: without one, a producer that is faster than its consumer fills the memory.

### `select`

```tsootr fragment
loop {
    select {
        job = jobs.recv()      => handle(job ?? break),
        _   = shutdown.recv()  => break,
        after(30s)             => log.info("idle"),
    }
}
```

`select` waits on several channel operations and runs the first one that becomes ready. When several are ready at once, it picks fairly at random. `default =>` makes it non-blocking. An arm can also send a value; it says what happens when the channel is closed, with `try` or `catch`: `_ = tx.send(x) catch {} => …`. `after` needs the capability `Clock`.

## Data parallelism: `parallel for`

For CPU-bound work, `parallel for` splits an iteration over the worker pool. It is a scope: it finishes when every iteration has run.

```tsootr fragment
fn thumbnails(images: List<Image>) -> List<Image> {        // Image from std/image
    mut out = List<Image>.with_len(images.len());
    parallel for i, img in images.enumerate() {
        out[i] = img.resize(.Contain(256, 256));   // disjoint index writes: allowed
    }
    out
}
```

The rules for the body are the capture rules above. Reads of outer values are shared borrows. Writes are allowed only to the element projection of the current iteration (`out[i]` where `i` is the loop index, or `for mut x in`), and the compiler proves those writes disjoint. Any other mutation is an error. For reductions, use the parallel iterator API:

```tsootr fragment
val total = orders.par_iter().map(fn(o) => o.amount).sum();
val by_region = orders.par_iter().group_by(fn(o) => o.region);
```

Options: `parallel(chunk: 1024, workers: 4) for ...`.

Work parallel enough for thousands of threads, such as matrix products or model inference, runs on the GPU instead ([19](19-gpu-programming.md)). Waiting for the GPU is a suspension point: the task parks and the worker runs other tasks.

## Shared state

When state really must be shared, use the synchronisation types from `std/sync`. All of them use closures, so a lock can never be held past its block:

```tsootr fragment
val hits = SyncSharedPtr.new(Atomic<Int>.new(0));
val cache = SyncSharedPtr.new(Mutex.new(Map<Str, Page>.new()));

fn get_page(cache: SyncSharedPtr<Mutex<Map<Str, Page>>>, url: Str) -> Page fails HttpError with Net {
    if cache.lock(fn(m) => m[url]?.copy()) is some(page) {
        return page
    }
    val page = try http.get(url).page();           // no lock held during I/O
    cache.lock(fn(mut m) => m[url] = page.copy());
    page
}
```

| Type | Purpose |
|---|---|
| `Mutex<T>` | exclusive access: `lock(fn(mut v) => ...)`, `try_lock` |
| `RwLock<T>` | `read(fn(v) => ...)`, `write(fn(mut v) => ...)` |
| `Atomic<T>` | `Int`, `UInt`, `Bool`: `load`, `store`, `add`, `compare_swap` (sequentially consistent by default) |
| `Once<T>` / `Lazy<T>` | lazy one-time initialisation |
| `Semaphore` | limit concurrency: `sem.acquire(fn() => ...)` |
| `WorkQueue<T>` | work that several tasks share: each item goes to one of them |
| `broadcast<T>()` | every subscriber receives every value |

A `Mutex.lock` held across a suspension point (I/O inside the closure) produces lint warning `lock-across-io`.

## Passing a scope down

Sometimes a helper needs to spawn into the caller's scope. Name the scope and pass its `Spawner`:

```tsootr fragment
fn start_workers(s: Spawner, n: Int, jobs: WorkQueue<Job>) -> () {
    for i in 0..n {
        val mine = jobs.copy();            // WorkQueue handles are cheap, shareable copies
        s.spawn worker(i, mine)            // `mine` moves into the task
    }
}

scope as s {
    start_workers(s, 8, queue)
}
```

`Spawner` is second-class, like a borrow, so it cannot be stored and therefore cannot outlive its scope. The tasks do outlive the helper function, so they can't borrow its variables: what they use is copied or moved. They also handle their own errors, because the types of `start_workers` don't show them to the scope.

## Long-lived background tasks

Services need tasks that live as long as the process (metrics flushers, cache refreshers). These belong in a scope owned by `main` or by the server:

```tsootr fragment
fn main() -> () fails Error {
    val cache = SyncSharedPtr.new(Cache.new());
    scope {
        spawn refresh_loop(cache);                 // runs until shutdown
        val server = try http.Server.bind(":8080");
        try server.serve(routes(cache))
    }
}
```

On SIGTERM, the runtime cancels the root scope. Tasks stop at their next suspension point, the server stops accepting connections, drains in-flight requests (the default grace period is 10 s), and `main` returns. Graceful shutdown comes for free.

Long-lived *connections* follow the same rule: a WebSocket or Server-Sent Events handler is a request task that runs until the client leaves or the server shuts down ([std/net/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#websockets)).

There is deliberately no *detached* spawn, that is, no way to start a task that keeps running after the code that started it has finished. Every task belongs to a scope, so none can be forgotten.

## Blocking and CPU-heavy code

- All `std` I/O is non-blocking under the hood. A task waiting on I/O frees its OS thread.
- A long CPU-bound computation doesn't block other tasks forever: the runtime can pause it at the end of each loop iteration and at the start of each function call, to let other tasks run (this is called *preemption*). Request latency stays bounded.
- Calls into foreign code marked `@blocking` run on a separate blocking pool (see [calling C](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#calling-c--calls)).

## The runtime model

- **M:N work-stealing scheduler.** Many tasks (M) run on a few operating-system threads (N), and a thread that runs out of work takes waiting tasks from a busy one. By default there is one worker thread per core (`TSOOTR_WORKERS` overrides it). Each task starts with a small stack that grows on demand.
- **I/O reactor:** epoll on Linux, kqueue on macOS/BSD, IOCP on Windows.
- **Task cost:** about 1 µs to spawn and under 1 KiB of resident memory at rest, so a million concurrent connections are practical.
- **Determinism in tests:** under `tsootr test`, the scheduler can run in *deterministic mode* with a seeded, single-threaded interleaving (see [11 — Testing](11-testing.md#testing-concurrent-code)). It replays failing interleavings from the printed seed.

## Design rationale

- **No function colouring.** async/await splits the ecosystem (sync vs async libraries, `block_on`, "async traits"). Go and Java's virtual threads have shown that stackful lightweight tasks give the same throughput for services with far better DX.
- **Structured, not fire-and-forget.** Unstructured `go` statements cause leaked goroutines, lost errors and missed cancellations. A scope makes these impossible and gives cancellation and error propagation for free. (Prior art: Trio nurseries, Kotlin coroutine scopes, Java `StructuredTaskScope`, Swift task groups.)
- **Race freedom without a borrow checker.** Because values are never aliased and borrows are second-class, checking a scope is local: the compiler only needs to see which outer variables each `spawn` body reads or writes.
- **One rule, no exceptions.** `spawn` needs a `scope` everywhere, `main` included. An implicit scope in `main` would save two lines, but it would add a special case to learn, and code moved out of `main` into a function would stop compiling.
