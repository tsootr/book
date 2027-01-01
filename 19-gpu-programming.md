# 19. GPU programming

A graphics processor (GPU) is a second processor with thousands of small cores. Each core is slower than a CPU core, but together they do the same computation on huge amounts of data far faster: multiplying the matrices of a language model, resizing thousands of images, scanning a large table. Running a large language model (LLM) at a useful speed is practically impossible without one.

Tsootr programs the GPU **in Tsootr**. A function marked `@kernel` runs on the GPU, and the compiler turns it into the native code of each GPU family: NVIDIA, AMD, Apple, Intel, Qualcomm and the GPUs of phones, and the GPU of a web browser. The same source runs on all of them, and the tests run on the CPU without any GPU. The runtime API is in [std/gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md); ready-made operations for LLM inference (matrix products, attention, normalisation) are in [std/gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md).

There are two ways to write a kernel:

- a **tile kernel** (`@tile_kernel`) works on whole blocks of a matrix at a time: load a block, multiply blocks, store a block. It is the simpler style for machine-learning code, and it runs on every target, including **NPUs** (processors built only for neural networks, such as Huawei's Ascend), which have no threads in the GPU sense ([tile kernels](#tile-kernels));
- a **thread kernel** (`@kernel`) is written for one thread, which runs thousands of times at once. It gives full control, for irregular work, and runs on GPUs ([kernels](#kernels)).

```tsootr
import std/gpu;
import std/gpu.{Buffer, Grid};

/// out[i] = a * x[i] + y[i], one GPU thread per element.
@kernel
fn scale_add(a: Float32, x: Buffer<Float32>, y: Buffer<Float32>, mut out: Buffer<Float32>) -> () {
    val i = gpu.thread_id();
    if i < out.len() {
        out[i] = a * x[i] + y[i];
    }
}
```

A program that runs it:

```tsootr
fn main() -> () fails Error {
    val dev = try gpu.best();                       // the fastest GPU of the machine
    val x = try dev.upload([1.0, 2.0, 3.0]);
    val y = try dev.upload([10.0, 20.0, 30.0]);
    mut out = try dev.alloc<Float32>(3);
    val q = dev.queue();
    q.launch(scale_add(2.0, x, y, &out), grid: Grid.threads(3));
    println("{try out.download()}");                // waits for the GPU
}
// Output: [12.0, 24.0, 36.0]
```


> The exact rules of this chapter are in the reference: [kernels](https://github.com/tsootr/reference/blob/main/kernels.md). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## How a GPU runs code

A GPU program is a **kernel**: one function that the GPU runs many times at once, once per **thread**. Every thread runs the same code, and each one asks for its own number (`gpu.thread_id()`) to decide which part of the data it works on. To add two lists of a million numbers, you launch a million threads, and thread `i` adds element `i`.

Threads are organised in three levels, because the hardware is:

| Level | What it is | Typical size | What its threads share |
|---|---|---|---|
| **subgroup** | threads that execute each instruction together, in lockstep | 32 (NVIDIA, Apple), 32 or 64 (AMD), 8 to 32 (Intel) | they can exchange values directly, in one instruction |
| **group** (workgroup) | threads that run on the same core cluster | chosen at launch, up to 1024 | a small, fast **shared memory**, and barriers |
| **grid** | all the threads of one launch | as many as the data needs | only the GPU's main memory |

The GPU has its own memory (except on Apple and other *integrated* GPUs, where CPU and GPU share it). Data is copied into **buffers** in GPU memory, kernels read and write those buffers, and results are copied back. Copies are slow compared with computation, so a program keeps data on the GPU as long as possible: model weights are uploaded once and used for every request.

A launch doesn't wait: the CPU puts work in a **queue** and continues. The GPU runs the queue in order. A task waits only when it needs a result, and waiting parks the task, so the server keeps handling other requests ([13](13-concurrency.md)).

## Kernels

A kernel is a function marked `@kernel`. It is written in a subset of Tsootr that the GPU can run:

- **Parameters** are `Buffer<T>` or `ReadBuffer<T>` (read), `mut Buffer<T>` (read and write), and plain values: numbers, `Bool`, `[T; N]` arrays and `@derive(Plain)` structs ([05](05-structs-and-variants.md)). A parameter marked `comptime` must be a constant at the launch site; each distinct value compiles a separate, specialised kernel (tile sizes are the usual example).
- **The body** can use local variables, `if`, `match`, loops, arithmetic and the math methods of the number types ([std/math](https://github.com/tsootr/lang/blob/main/docs/std/math.md)), and call ordinary functions that follow the same rules.
- **Not allowed:** anything that allocates on the heap (`List`, `Str`, `Map` growth), capabilities (no I/O from the GPU), [traits as types](09-traits-and-generics.md#traits-as-types), recursion, closures stored beyond the call, `fails` and `try` (a kernel can't return an error; see [panics](#bounds-checks-overflow-and-panics)). The compiler explains which rule a call breaks: `` `format` allocates, which a kernel can't do ``.
- **A kernel returns nothing.** Results are written into `mut Buffer` parameters.

Calling a kernel from CPU code doesn't run it. It checks the arguments like any call and produces a *launch description*, which `queue.launch` sends to the GPU with a grid:

```tsootr fragment
q.launch(scale_add(2.0, x, y, &out), grid: Grid.threads(n, group: 256));
```

Kernels are also ordinary functions for testing: under the CPU implementation of the `Gpu` capability, the same launch runs on the CPU ([testing](#testing-without-a-gpu)).

## Inside a kernel

| Built-in | Meaning |
|---|---|
| `gpu.thread_id() -> Int` | the thread's number in the grid, from 0; `gpu.thread_id2() -> (Int, Int)` and `thread_id3()` for 2D and 3D grids |
| `gpu.group_id() -> Int`, `gpu.local_id() -> Int`, `gpu.group_size() -> Int` | the group's number, the thread's number in its group, the group's size |
| `gpu.subgroup_id() -> Int`, `gpu.lane() -> Int`, `gpu.subgroup_size() -> Int` | the same for the subgroup; a thread of a subgroup is a *lane* |
| `gpu.shared<[T; N]>() -> Shared<[T; N]>` | an array in the group's shared memory, one per group; indexed like an array |
| `gpu.barrier()` | waits until every thread of the group reaches this point, so that values written to shared memory before it are visible to all threads after it |

### Subgroup and group operations

The threads of a subgroup can combine their values in a single step, without memory:

| Signature | Description |
|---|---|
| `gpu.subgroup.sum(x: T) -> T` | the sum of `x` over the subgroup, given to every lane; also `max`, `min`, `product` |
| `gpu.subgroup.broadcast(x: T, lane: Int) -> T` | the value of `x` in lane `lane` |
| `gpu.subgroup.shuffle(x: T, lane: Int) -> T` | the value of `x` in any lane, possibly different per lane |
| `gpu.subgroup.ballot(c: Bool) -> UInt64` | one bit per lane where `c` is true |
| `gpu.subgroup.prefix_sum(x: T) -> T` | the sum of `x` over this lane and every lower lane; `exclusive_sum` leaves out this lane. Compaction, histograms, sorting |
| `gpu.group.sum(x: T) -> T` | the sum over the whole group (uses subgroup operations and shared memory); also `max`, `min`, `prefix_sum`, `exclusive_sum` |

### Atomics

An atomic operation reads, changes and writes one buffer element as a single step, so that two threads updating the same element don't lose an update: `out.atomic_add(i, x)`, `atomic_max`, `atomic_min`, `atomic_exchange`, `atomic_compare_exchange`, on `Int32`, `UInt32`, `Int64`, `UInt64` and `Float32` elements.

### Uniform control flow

`gpu.barrier()`, the subgroup and group operations, and matrix tiles must be reached by **every** thread of the group (or subgroup) together. A barrier inside an `if` that depends on the thread's number would wait forever for the threads that skipped it. The compiler checks this: such an operation is only allowed where every condition around it has the same value for all threads of the group (it depends only on parameters, constants and `group_id()`). Otherwise it is a compile error that names the condition.

## Matrix tiles

LLM inference spends most of its time multiplying matrices. Modern GPUs have **matrix units** that multiply small blocks of a matrix in one instruction, many times faster than ordinary arithmetic. Each vendor's units have different shapes and instructions; Tsootr offers one portable unit of work, the 16×16 tile:

```tsootr
# import std/gpu.{Tile16};
// One subgroup computes a 16×16 block of C = A × B (A is m×k, B is k×n, row-major;
// m, n and k are multiples of 16). Launched with one group of one subgroup per block.
@kernel
fn matmul_tile(a: Buffer<Float16>, b: Buffer<Float16>, mut c: Buffer<Float32>, k: Int, n: Int) -> () {
    val (row, col) = (gpu.group_id() / (n / 16) * 16, gpu.group_id() % (n / 16) * 16);
    mut acc = Tile16<Float32>.zero();
    for step in 0..k / 16 {
        val ta = Tile16<Float16>.load(a, at: row * k + step * 16, stride: k);
        val tb = Tile16<Float16>.load(b, at: step * 16 * n + col, stride: n);
        acc = acc.mma(ta, tb);                         // acc += ta × tb
    }
    acc.store(&c, at: row * n + col, stride: n);
}
```

- A tile is held by the whole subgroup together: each lane keeps a few of its 256 values. All lanes must take part ([uniform control flow](#uniform-control-flow)).
- Input tiles hold `Float16`, `BFloat16` or `Int8`; accumulators hold `Float32` (or `Int32` for `Int8` inputs). `mma` means "multiply and accumulate".
- In a [tile kernel](#tile-kernels), `tile.dot` does the same on tiles of any compile-time size, without managing subgroups; `Tile16` is the thread-kernel building block.
- The compiler maps tiles to the matrix units of each target: tensor cores on NVIDIA, matrix cores on AMD, XMX on Intel, simdgroup matrices on Apple, cooperative-matrix instructions on Vulkan. Where a unit is smaller than 16×16, several are combined; where there is none (older GPUs, WebGPU today), ordinary arithmetic computes the same result.

## Tile kernels

Most machine-learning code works on blocks: a matrix product is computed block by block, a softmax row by row. A tile kernel describes the work of **one program** on whole blocks, called *tiles*, and leaves it to the compiler to spread each tile over threads, vector units and matrix units. A launch runs many programs at once; each one asks for its number (`tile.program_id(axis)`) to know which block of the output it computes.

```tsootr
import std/gpu/ops.{Tensor};

/// C = A × B. Each program computes one bm × bn block of C.
@tile_kernel
fn matmul(a: Tensor<Float16>, b: Tensor<Float16>, mut c: Tensor<Float32>,
          comptime bm: Int, comptime bn: Int, comptime bk: Int) -> () {
    val row = tile.program_id(0) * bm;
    val col = tile.program_id(1) * bn;
    mut acc = Tile<Float32>.zeros([bm, bn]);
    for k in (0..a.shape()[1]).step_by(bk) {
        val ta = tile.load(a, at: [row, k], shape: [bm, bk]);   // a bm × bk block of A
        val tb = tile.load(b, at: [k, col], shape: [bk, bn]);
        acc = tile.dot(ta, tb, acc);                             // acc += ta × tb
    }
    tile.store(&c, at: [row, col], acc);
}

/// Each row of `out` becomes softmax(row of `x`): positive weights adding up to 1.
@tile_kernel
fn softmax_rows(x: Tensor<Float32>, mut out: Tensor<Float32>, comptime cols: Int) -> () {
    val row = tile.program_id(0);
    val v = tile.load(x, at: [row, 0], shape: [1, cols], pad: Float32.NEG_INFINITY);
    val e = (v - v.max(axis: 1)).exp();            // padding becomes exp(-∞) = 0
    tile.store(&out, at: [row, 0], e / e.sum(axis: 1));
}
```

```tsootr fragment
q.launch(matmul(a, b, &c, 64, 64, 32), grid: Grid.programs(m.div_ceil(64), n.div_ceil(64)));
q.launch(softmax_rows(x, &out, 1024), grid: Grid.programs(rows));
```

### Rules and operations

- **Parameters** are `Tensor<T>` (read), `mut Tensor<T>` (written) from [gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#tensors), plain values, and `comptime` parameters ([04](04-functions.md#compile-time-parameters)). The rest of the [kernel rules](#kernels) apply: no heap, no capabilities, no `fails`.
- **Positions and shapes are fixed-size arrays**, never lists, since a kernel can't allocate: `at: [row, k]` is an `[Int; 2]`. Inside a kernel, a tensor has a fixed number of dimensions (its *rank*): `t.shape()` returns an `[Int; R]` and `t.dim(i)` one size. The kernel is compiled for the rank of the tensors it is launched with, like a `comptime` parameter, and launching it with another rank compiles another copy.
- **Tile shapes are compile-time constants**, usually from `comptime` parameters. Combining tiles of incompatible shapes is a compile error that shows both shapes.
- A tile is a value: it can be stored in local variables, passed to functions and changed in loops.

| Operation | Description |
|---|---|
| `tile.program_id(axis: Int) -> Int`, `tile.programs(axis: Int) -> Int` | this program's number, and how many there are, along an axis of the grid |
| `tile.load(t: Tensor<T>, at: [Int; R], comptime shape: [Int; R], pad: T = 0) -> Tile<T>` | the block of `t` starting at `at`; elements outside `t` read as `pad` |
| `tile.store(t: mut Tensor<T>, at: [Int; R], v: Tile<T>) -> ()` | writes the block; elements that fall outside `t` are skipped |
| `tile.load_rows(t: Tensor<T>, rows: Tile<Int32>, col: Int, comptime width: Int) -> Tile<T>` | gathers whole rows whose numbers come from data: the rows of an embedding table for a list of token ids, the pages of a KV cache from a page table. Rows outside `t` read as zeros |
| `t[i, j]`, `t[i, j] = x` | one element, read or written; bounds-checked like a buffer in a thread kernel. For small values the kernel needs one at a time: a sequence's length, an entry of a page table |
| `Tile<T>.zeros(shape)`, `Tile<T>.full(shape, x)`, `tile.arange(n) -> Tile<Int32>` | new tiles; `arange(n)` is `[0, 1, …, n - 1]` |
| `+ - * /`, unary `-`, comparisons as `lanes_lt`… | element by element; a dimension of size 1 is repeated to match the other tile (*broadcasting*) |
| `exp`, `ln`, `sqrt`, `rsqrt`, `abs`, `sin`, `cos`, `tanh`, `erf`, `sigmoid`, `pow(b)`, `max(b)`, `min(b)`, `convert<U>()` | element by element. `convert` rounds to nearest and saturates for integer results |
| `bit_and`, `bit_or`, `bit_xor`, `shl(n)`, `shr(n)`, `bitcast<U>()` | element by element on integer tiles; `bitcast` sees the bits as another type of the same size (`UInt16` as `Float16`). Unpacking quantized weights |
| `tile.unpack4(v: Tile<UInt8>) -> Tile<UInt8>` | splits each byte into its low and high 4 bits, doubling the last dimension: 4-bit weights |
| `fn sum(self, axis: Int) -> Tile<T>`, `max`, `min`, `argmax`, `argmin` | reduces one dimension to size 1 |
| `fn cumsum(self, axis: Int) -> Tile<T>` | running sums along one dimension: top-p sampling, positions of selected elements |
| `tile.sort(v: Tile<T>, axis: Int, descending: Bool = false) -> (Tile<T>, Tile<Int32>)` | sorts along one dimension, also giving each value's original position |
| `tile.topk(v: Tile<T>, comptime k: Int, axis: Int) -> (Tile<T>, Tile<Int32>)` | the `k` largest values along one dimension and their positions, without a full sort |
| `tile.random(seed: UInt64, counter: Tile<Int32>) -> Tile<Float32>` | uniform numbers in `[0, 1)`, one per element of `counter`; the same seed and counters give the same numbers on every device. Built on `std/gpu/rand.philox`, a counter-based generator written in Tsootr that thread kernels and CPU code can call too |
| `tile.dot(a: Tile<T>, b: Tile<T>, acc: Tile<A>) -> Tile<A>` | `acc + a × b` for an M × K and a K × N tile, on the matrix units; inputs `Float16`, `BFloat16`, `Int8` or `F8E4M3`, accumulator `Float32` or `Int32` |
| `tile.scaled_dot(a: Tile<T>, a_scale: Tile<S>, b: Tile<U>, b_scale: Tile<S>, acc: Tile<Float32>) -> Tile<Float32>` | the same for block-scaled formats (MXFP4, `Fp8Block`): each block of 32 values along K carries one scale. Uses the matrix units' scaled instructions where they exist, otherwise expands the blocks first |
| `tile.where(mask: Tile<Bool>, a: Tile<T>, b: Tile<T>) -> Tile<T>` | per element, from `a` where `mask` is true, otherwise from `b` |
| `fn reshape(self, shape)`, `fn transpose(self)`, `fn broadcast(self, shape)` | |
| `tile.atomic_add(t: mut Tensor<T>, at: [Int; R], v: Tile<T>) -> ()` | adds the block into `t`, safe when several programs add to the same elements |

Quantized weights reach a tile kernel as a byte tensor (`QTensor.blocks()`, [gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#compressed-weights-qtensor)). The kernel loads a tile of bytes, takes the scales out with `bitcast`, splits the 4-bit values with `unpack4`, and converts them before `tile.dot`; thread kernels can instead see the same bytes as `@repr(packed)` block structs with `Buffer.view` ([05](05-structs-and-variants.md#memory-layout)).

### How tile kernels run

- **On a GPU**, each program becomes one group of threads. The compiler splits each tile across the threads of the group, uses shared memory and subgroup operations for reductions, and sends `tile.dot` to the matrix units.
- **On an NPU** such as Huawei's Ascend, a processor core doesn't run thousands of threads: it runs one program that sends whole blocks to a matrix unit (16 × 16 × 16 multiplications in one step), to a vector unit (element-wise work and reductions), and copies blocks between the main memory and a small on-chip memory. A tile kernel maps onto this directly: each program runs on one core, `tile.dot` uses the matrix unit, the other operations use the vector unit, and the compiler turns loads and stores into block copies, overlapping the copy of the next block with the computation on the current one.

The same source therefore runs on GPUs and NPUs. Thread kernels (`@kernel`) need threads, so they run only on GPUs: launching one on an NPU fails with `GpuError.Unsupported`, and `Feature.Threads` ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#devices)) says which devices can run them.

### Safety of tile kernels

- Loads and stores are clipped to the tensor, so a tile kernel can't read or write outside a tensor, and there are no bounds-check panics for tiles.
- Stores whose position is computed from `program_id` and the tile shape (`at: [tile.program_id(0) * BM, …]` with a `[BM, …]` tile) are proven not to overlap between programs: such kernels are free of data races by proof. Other stores compile with the `gpu-unproven-write` warning and are checked by `CpuGpu` in tests; `tile.atomic_add` is always safe.

### Which style to use

| Use a tile kernel (`@tile_kernel`) for | Use a thread kernel (`@kernel`) for |
|---|---|
| matrix products, attention, normalisation, softmax, element-wise work | irregular work: scatter, histograms, sparse data, sorting |
| code that must also run on NPUs | algorithms that need control over each thread and subgroup |
| most code: shorter, and race-free by proof in common cases | code the tile operations can't express |

The operations of [gpu/ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md) are written as tile kernels, so they run on every target.

## Using features of one GPU family

GPUs differ: some have 8-bit float arithmetic, some don't; subgroup sizes differ. A kernel can test the target **at compile time** and keep a portable path for the others:

```tsootr fragment
if comptime gpu.target().has(.Fp8) {
    // 8-bit float path
} else {
    // Float16 path
}
```

`gpu.target()` describes the GPU family the kernel is being compiled for: its backend, its features and its subgroup size if fixed. There is no inline assembly: a new hardware feature becomes available through a new built-in.

## Safety on the GPU

The guarantees of Tsootr carry over, with one documented exception.

### Bounds checks, overflow and panics

Indexing a buffer is bounds-checked and integer arithmetic panics on overflow, as on the CPU. A GPU can't unwind, so a thread that fails sets an error flag on the device and stops; the other threads finish. The next operation that waits on that queue fails with `GpuError.KernelPanicked`, which names the kernel, the thread and the reason (`index 4096 out of bounds for length 4096`). The bounds-check removal rules of [18](18-writing-libraries.md#bounds-checks) apply: in the first example, the `if i < out.len()` test removes the check on `out[i]`; the checks on `x[i]` and `y[i]` stay, because those buffers could be shorter.

### Buffers and the CPU

The CPU never touches GPU memory directly: it uploads, downloads and launches through a queue. The runtime records which queued operations use each buffer, and orders them: a download waits for the kernels that write the buffer, and a kernel that reads a buffer waits for the upload. Dropping a buffer that queued work still uses frees it after that work. So there are no races between the CPU and the GPU, and no use of freed memory.

### Races between GPU threads

Two threads writing the same element in the same launch (or one writing while another reads) is a data race: the result depends on timing. The compiler **proves** the absence of races for the patterns that cover most kernels:

- each thread writes only elements whose index is computed from its own `thread_id()` in a way the compiler can show to be different for each thread (`out[i]`, `out[i * stride + j]` with `j < stride`);
- writes through atomics;
- shared memory written and read in phases separated by `gpu.barrier()`, with each thread writing its own `local_id()` slot.

A write the compiler can't prove compiles with the warning `gpu-unproven-write` ([17](17-tooling-and-ai.md#lints)). The CPU implementation used by tests (`CpuGpu`) checks every such write at run time and fails the test on a race or a missing barrier. **This is weaker than on the CPU**, where data races are impossible: for GPU code that the compiler can't analyse, races are found by tests, not ruled out by the compiler. The `gpu-unproven-write` warnings show where to look.

## Testing without a GPU

GPU code needs the `Gpu` capability, like I/O needs `Fs` or `Net` ([12](12-capabilities.md)). Tests hold no capabilities, so they provide one, usually `CpuGpu`:

```tsootr
# import std/gpu.{CpuGpu};
test "scale_add matches the CPU version" for (xs: List<Float32>) in any {
    using Gpu = CpuGpu.new() {
        val dev = try gpu.best();
        val x = try dev.upload(xs);
        mut out = try dev.alloc<Float32>(xs.len());
        dev.queue().launch(scale_add(2.0, x, x, &out), grid: Grid.threads(xs.len()));
        expect_eq(try out.download(), xs.map(fn(v) => 3.0 * v));
    }
}
```

`CpuGpu` runs every thread on the CPU, in a fixed, reproducible order, with every bounds check and race check active. It emulates subgroups of a chosen size (`CpuGpu.new(subgroup: 32)`), so code that assumes one size is caught by running the tests with another. `tsootr test --gpu=all` runs the same tests again on each real GPU backend of the machine ([CLI](https://github.com/tsootr/lang/blob/main/docs/reference/L0112.md)).

## Targets

The compiler produces the GPU code itself; building needs no vendor toolkit. `tsootr.toml` lists the targets to include ([10](10-modules-and-packages.md#packages)):

```toml
[gpu]
targets = ["cuda:sm_80", "rocm:gfx1100", "metal", "vulkan", "webgpu", "ascend"]
```

| Target | GPUs | Code produced |
|---|---|---|
| `cuda:<arch>` | NVIDIA | PTX, loaded by the NVIDIA driver |
| `rocm:<arch>` | AMD | AMDGPU code objects, loaded by HIP |
| `metal` | Apple | Metal shading language source, generated by the compiler and compiled by the Metal framework when the kernels are first loaded |
| `vulkan` | every vendor with a Vulkan driver: Intel, AMD, NVIDIA, Qualcomm, Arm, … | SPIR-V |
| `webgpu` | the GPU of a browser, through WebGPU | WGSL; needs the browser target `wasm32-web`, which is still an open question ([system layer](https://github.com/tsootr/reference/blob/main/system-layer.md#per-platform)) |
| `ascend` | Huawei Ascend NPUs (Atlas A2, A3, Ascend 950) | AscendNPU IR; tile kernels only |

Every code generator is part of the Tsootr compiler, and every driver is called from the standard library, which is written in Tsootr ([system layer](https://github.com/tsootr/reference/blob/main/system-layer.md#per-platform)). Two targets end in source or intermediate code that the vendor's software finishes on the user's machine: Metal (generated Metal source, compiled by the Metal framework, which is part of the operating system) and Ascend (below). Neither needs code written by hand in another language.

At run time, the program picks the best backend of the machine: the vendor's own (CUDA, HIP, Metal) when its driver is installed, otherwise Vulkan. `vulkan` is the portable fallback and the only target for Intel, Qualcomm and mobile GPUs.

**Ascend.** The compiler produces AscendNPU IR, the open intermediate form that Huawei publishes for its compiler. The last step, from that form to the NPU's machine code, is done by Huawei's compiler from the CANN software, which must be installed on the machine to run anything on an Ascend NPU. It runs when the program first loads its kernels on that machine, and the result is cached, so building still needs no vendor toolkit. This is the only target whose last compilation step is a vendor tool.

**Other GPUs from Chinese vendors.** GPUs with threads like other GPUs are reached through `vulkan` when the vendor ships a Vulkan driver (Moore Threads does). Vendors whose software is compatible with CUDA or HIP only at the source-code level (Hygon, MetaX, Biren and others) are not covered by the `cuda` and `rocm` targets, which produce machine-level code; native targets for them are an open question ([design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#chinese-accelerators)). NPUs of other vendors (Cambricon, Enflame) could be added through tile kernels, if their vendor publishes a compiler entry point as Huawei does. The drivers are loaded when the program starts; a program built with GPU targets still starts on a machine without a GPU, and `gpu.best()` fails with `NoDevice` ([std/gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#devices)).

## Design rationale

- **Kernels in Tsootr, compiled per vendor.** The alternatives were studied in detail ([design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#research-gpu-compute-december-2026)). A portable API layer such as OpenCL lacks Apple support and access to matrix units; a single portable path through Vulkan works everywhere but gives up 10–35 % on NVIDIA; wrapping one vendor's platform excludes the others. Compiling one source to each vendor's native code gives native speed everywhere, as several recent systems have shown, and keeps one language for the whole program.
- **A subset, not a separate language.** Kernels use the same syntax, types and math methods, and are tested with the same tools. The rules that differ (no heap, no capabilities, uniform barriers) all follow from what the hardware can do, and the compiler explains each one.
- **Two kernel styles.** Tile kernels describe work at the level of blocks, which is how matrix units and NPUs work, and which lets the compiler prove the absence of races in most kernels. Thread kernels remain for irregular work that blocks can't express. The tile style follows tile-based kernel languages for GPUs, which also run on Ascend through Huawei's AscendNPU IR ([design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#chinese-accelerators)).
- **One portable tile size.** 16×16 tiles can be built from the matrix units of every current vendor. Exposing each vendor's shapes would tie kernels to one family; a fixed portable size loses little, because the compiler composes the native instructions.
- **The race-freedom gap is stated, not hidden.** Proving every GPU write disjoint would reject most real kernels (reductions, scatter, tiled algorithms). Proving the common patterns, warning on the rest and checking them in tests is the honest middle; it is listed among the open questions in [design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#known-risks-and-open-questions).
- **A capability.** The GPU is a device the program talks to, like the network. Making it a capability gives tests a CPU implementation with stronger checks than any real GPU, and makes it visible in `tsootr audit` which libraries use a GPU.
