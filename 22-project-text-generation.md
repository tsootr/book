# 22. Project: a text generation service

A language model is a program that, given some text, gives a score to every possible next piece of text. Generating an answer means repeating that step: choose a piece, add it to the text, ask again. This chapter builds **tinygen**, a web service that runs such a model on a GPU and streams the text to the client as it is generated.

Running the model is the smaller part of the work; the [standard library's inference operations](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md) do the arithmetic. The rest is the subject of this chapter. One GPU serves many clients at once, so their requests must be grouped. GPU memory is limited and must be shared fairly. A client that disconnects must stop costing GPU time. And all of it must be testable on a laptop without a GPU. By the end you will know how to put GPU work behind an HTTP API, and how to structure a service around one scarce resource.

<!-- project: examples/projects/tinygen -->

> The complete project is in [examples/projects/tinygen](https://github.com/tsootr/examples/tree/main/projects/tinygen). Each code block below is part of one of its files, named above the block.

What you need: chapters 1 to 14, and [chapter 19](19-gpu-programming.md) for what a GPU is and how work is queued on it. [Chapter 20](20-project-link-shortener.md) shows the structure of a service in more detail; this chapter doesn't repeat it.

## What you will build

| Request | What it does |
|---|---|
| `POST /v1/generate` | `{"prompt": "…", "max_tokens": 128, "temperature": 0.8}`: streams the generated text as Server-Sent Events |
| `GET /health` | answers `ok` |

The project ships no trained model: models are large files, made with training tools outside the scope of this book. It runs any model directory in its format, and it has a small model built in, made by hand, whose next token is always the one after the last. After `abc` it writes `defg…`. That model makes every output predictable, which is what tests need:

```console
$ tsootr run &
$ curl -N localhost:8080/v1/generate -d '{"prompt": "abc", "max_tokens": 4, "temperature": 0}'
event: token
data: d

event: token
data: e

event: token
data: f

event: token
data: g

event: done
data: {"reason":"length","prompt_tokens":3,"generated_tokens":4}
```

Server-Sent Events keep the response open and send each piece of text as soon as it exists ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#server-sent-events)), so the client sees the answer appear word by word instead of waiting for all of it.

## How generation works

Four ideas are enough for this chapter:

- **Tokens.** The model reads and writes numbers called *tokens*, each standing for a piece of text. tinygen uses the simplest choice: each byte of the text is a token (0 to 255), and token 256, `END`, means "the text is finished". Real models use a *tokenizer* that maps whole words and parts of words to tokens, which makes texts several times shorter; tokenizers change with each model family and come from packages ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#what-is-not-here)).
- **One step gives scores for the next token.** The model turns the tokens so far into a list of 257 scores, one per possible next token. Choosing among them is *sampling* (below).
- **The prompt is read once, then one token per step.** Reading the prompt processes all its tokens in one pass. After that, each step processes only the newest token.
- **The KV cache remembers the past.** For each token it has processed, the model keeps two vectors per layer, the *keys* and *values*, in GPU memory. A step reads them instead of recomputing them ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#attention)). This memory grows with every token of every conversation, and it is what limits how many requests can run at once.

## The project

```text
tinygen/
├── tsootr.toml          [gpu] lists the GPU families to compile for
├── tinygen.toml        settings: port, model, limits
└── src/
    ├── main.tsr        configuration and startup                        (module ~)
    ├── model/          the model: loading weights, one step             (module ~/model)
    │   ├── model.tsr
    │   ├── forward.tsr
    │   ├── counting.tsr
    │   └── model_test.tsr
    ├── gen/            the generator: batching, sampling, text          (module ~/gen)
    │   ├── generator.tsr
    │   ├── text.tsr
    │   └── gen_test.tsr
    └── web/            the HTTP endpoint                                (module ~/web)
        ├── routes.tsr
        └── routes_test.tsr
```

```toml file=tsootr.toml
[gpu]
targets = ["cuda:sm_80", "rocm:gfx1100", "metal", "vulkan", "ascend"]
```

The program is compiled for each GPU family listed, and picks the right code for the GPU it finds when it starts ([19](19-gpu-programming.md#targets)). No vendor toolkit is needed to build it.

## The model

A model is a list of *layers* with the same structure, plus a table that turns tokens into vectors (`embed`) and a matrix that turns the last vector into scores (`output`). Each layer holds matrices of *weights*:

```tsootr file=src/model/model.tsr
/// The weights of one layer. Matrices are compressed, one output per row.
export(package) struct Layer {
    attn_norm: Tensor<Float32>,
    wq: QTensor,
    wk: QTensor,
    wv: QTensor,
    wo: QTensor,
    ffn_norm: Tensor<Float32>,
    w_gate: QTensor,
    w_up: QTensor,
    w_down: QTensor,
}

/// A model whose weights are on the GPU.
export(package) struct Model {
    device: Device,
    config: ModelConfig,
    embed: QTensor,
    layers: List<Layer>,
    final_norm: Tensor<Float32>,
    output: QTensor,
}
```

A `QTensor` holds compressed weights: blocks of small integers with a scale each, a quarter or half the size of 16-bit numbers ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#compressed-weights-qtensor)). Generating a token reads every weight once, so smaller weights mean faster generation.

### Loading weights

A model directory has a `model.json` that describes each tensor (its shape, its compression format, and where its bytes are) and a `weights.bin` that holds the bytes. Loading checks each tensor against the shape the model needs, then uploads its bytes from the file:

```tsootr file=src/model/model.tsr
impl Weights {
    /// Where the tensor is, after checking that it has the shape the model needs.
    fn find(self, name: Str, shape: List<Int>) -> TensorInfo fails LoadError {
        val info = self.tensors[name]?.copy() ?? fail .Missing(name: name);
        guard info.shape == shape else {
            fail .BadTensor(name: name, reason: "shape {info.shape:?}, expected {shape:?}");
        }
        info
    }

    fn upload(self, device: Device, info: TensorInfo) -> Buffer<Byte> fails LoadError with Fs =>
        try device.upload_file(self.path, info.offset..info.offset + info.size);

    /// Compressed weights.
    fn quant(self, device: Device, name: Str, shape: List<Int>) -> QTensor fails LoadError with Fs {
        val info = try self.find(name, shape);
        guard info.format is some(format) else {
            fail .BadTensor(name: name, reason: "expected compressed weights");
        }
        try QTensor.from_buffer((try self.upload(device, info)).freeze(), format, info.shape)
    }
```

- **Shapes are checked when the model is loaded.** A wrong shape inside a GPU operation is a bug and panics ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#operations)). A model file comes from outside the program, so its shapes are checked against the configuration first, and a bad file gives an error that names the tensor.
- **`upload_file` reads the file straight into GPU memory, in pieces.** A model of several gigabytes never has to fit in the CPU's memory ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#buffers)).
- **`freeze` makes the weights read-only**, so they can be shared without copying.

## One step of the model

`forward` runs the model on new tokens. It is the same code for reading a prompt and for generating, and for one sequence or several:

```tsootr file=src/model/forward.tsr
/// Runs the model on new tokens and returns the scores of every possible
/// next token, one row per sequence.
///
/// `tokens` are split evenly between `seqs`: either one sequence with all
/// the tokens of its prompt, or several sequences with one new token each.
/// Their keys and values are added to `cache`.
export(package) fn forward(m: Model, q: Queue, mut cache: KvCache, tokens: List<Int32>, seqs: List<SeqId>) -> Tensor<Float32> fails GpuError {
    val per_seq = tokens.len() / seqs.len();
    // Each sequence continues where its cached tokens end.
    mut positions: List<Int32> = [];
    for s in seqs {
        for i in 0..per_seq { positions.push(Int32(cache.len(s) + i)); }
    }
    val tok = try Tensor.upload(m.device, tokens, [tokens.len()]);
    val pos = try Tensor.upload(m.device, positions, [positions.len()]);

    mut h = try ops.embedding(q, m.embed, tok);
    mut i = 0;
    for l in m.layers {
        val x = try ops.rms_norm(q, h, l.attn_norm);
        val qv = try ops.rope(q, try ops.linear(q, x, l.wq), pos, m.config.rope());
        val kv = try ops.rope(q, try ops.linear(q, x, l.wk), pos, m.config.rope());
        val vv = try ops.linear(q, x, l.wv);
        val a = try ops.attention(q, qv, kv, vv, &cache, layer: i, seqs: seqs, p: m.config.attention());
        h = try ops.add(q, h, try ops.linear(q, a, l.wo));
        val y = try ops.rms_norm(q, h, l.ffn_norm);
        val f = try ops.swiglu(q, try ops.linear(q, y, l.w_gate), try ops.linear(q, y, l.w_up));
        h = try ops.add(q, h, try ops.linear(q, f, l.w_down));
        i += 1;
    }
    // Only the last token of each sequence predicts what comes next.
    val last = if per_seq == 1 { h } else { h.slice(0, tokens.len() - 1..tokens.len()) };
    try ops.linear(q, try ops.rms_norm(q, last, m.final_norm), m.output)
}
```

You don't need to follow the mathematics to follow the program. Each layer has two parts, and each part adds its result to `h`, the vectors that represent the tokens:

- **Attention** (`wq` to `wo`) lets each token take information from the tokens before it. `ops.rope` marks each vector with the token's position, and `ops.attention` stores the new keys and values in the cache and reads the old ones.
- **The feed-forward part** (`w_gate` to `w_down`) transforms each token's vector on its own.

Each operation is queued on the GPU and returns at once ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#queues-and-launches)). `forward` doesn't wait for anything: the CPU queues the whole step, and the GPU works through it while the CPU moves on.

## A model you can check

A real model's output can't be predicted, so tests use a model whose output can. `Model.counting` builds one by hand, with the shape of a real model:

```tsootr file=src/model/counting.tsr
impl Model {
    /// A model made by hand, whose most likely next token is always the one
    /// after the last: after "a" it writes "bcd…", and after byte 255 it ends
    /// the text. It has the shape of a real model, so every operation runs,
    /// but the outputs of its attention and feed-forward parts are zero.
    /// For tests, and for trying the service with `model = "builtin:counting"`.
    fn counting(own device: Device) -> Model fails GpuError {
        val c = ModelConfig { vocab: 257, dim: 320, layers: 2, heads: 4, kv_heads: 4, head_dim: 80, ffn_dim: 640 };
        val q = device.queue();
        // Token t is represented by the unit vector t, and output row v reads
        // position v - 1, so token t gives the highest score to t + 1.
        val embed = try Tensor.upload(device, one_hot(c.vocab, c.dim, fn(r) => r), [c.vocab, c.dim]);
        val output = try Tensor.upload(device, one_hot(c.vocab, c.dim, fn(v) => (v + c.vocab - 1) % c.vocab), [c.vocab, c.dim]);
```

Its weights pass each token's vector through every layer unchanged, so the highest score always goes to the next token. The operations still run on real tensors of the right shapes, and the KV cache still fills, so the tests exercise the whole pipeline:

```tsootr file=src/model/model_test.tsr
test "the counting model counts, through the KV cache" {
    using Gpu = CpuGpu.new() {
        val m = try Model.counting(try gpu.best());
        val q = m.device.queue();
        mut cache = try m.new_cache(64);
        val s = try cache.add_sequence();

        // The prompt "ab": the last row predicts the token after "b".
        val first = try ops.argmax(q, try forward(m, q, &cache, [97, 98], [s]));
        expect_eq(try first.download(), [99]);
        expect_eq(cache.len(s), 2);

        // The next step continues from the cache.
        val second = try ops.argmax(q, try forward(m, q, &cache, [99], [s]));
        expect_eq(try second.download(), [100]);
    }
}
```

`CpuGpu` runs the operations on the CPU and checks every memory access ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#testing)), so these tests run on any machine. `tsootr test --gpu=all` runs them again on each GPU of the machine.

## One task owns the GPU

Many requests arrive at once, each in its own task ([13](13-concurrency.md)). If each request task ran the model itself, the service would have no control over the GPU: every request would compete for memory, and nothing could combine their work.

Instead, one task, the **generator**, does all the GPU work. Request handlers send it *jobs* through a channel, and it sends back pieces of text through a channel per job:

```text
request task ──Job──►┐                                  ┌──Piece──► request task ──► client
request task ──Job──►├─► channel ──► generator task ────┼──Piece──► request task ──► client
request task ──Job──►┘          (owns the GPU, the      └──Piece──► request task ──► client
                                 model and the cache)
```

```tsootr file=src/gen/generator.tsr
/// One request for text, sent by an HTTP handler to the generator.
export(package) struct Job {
    prompt: Bytes,
    max_tokens: Int,
    sampling: Sampling,
    /// Where the generated text goes; the handler streams it to the client.
    out: Sender<Piece>,
}
```

A job carries its own reply channel. The generator never needs to know about HTTP, and it is tested by sending it jobs directly.

### Generating several jobs at once

A step of the model reads every weight once, whether it computes the next token of one sequence or of eight. The weights are the expensive part to read, so eight sequences in one step take little more time than one. Grouping the active jobs into one step, called *batching*, multiplies how many tokens per second the GPU produces.

The generator's loop:

```tsootr file=src/gen/generator.tsr
/// Generates the jobs that arrive on `inbox`, several at a time, until the
/// channel is closed. It is the only code that uses the GPU, so it decides
/// alone how its memory is shared.
export(package) fn run_generator(model: Model, inbox: Receiver<Job>, limits: Limits) -> () fails GpuError {
    val q = model.device.queue();
    mut cache = try model.new_cache(limits.cache_tokens);
    mut waiting: List<Job> = [];
    mut active: List<Active> = [];
    mut reserved = 0;                       // cache tokens set aside for the active jobs
    loop {
        // With nothing to do, wait for a job. A closed channel means the server is stopping.
        if active.is_empty() && waiting.is_empty() {
            guard inbox.recv() is some(job) else { return; }
            waiting.push(job);
        }
        while waiting.len() < limits.max_batch && inbox.try_recv() is some(job) {
            waiting.push(job);
        }

        // Start waiting jobs, oldest first, while the batch and the cache have room.
        while active.len() < limits.max_batch && !waiting.is_empty() {
            val need = waiting[0].prompt.len() + waiting[0].max_tokens;
            guard reserved + need <= limits.cache_tokens else { break; }
            reserved += need;
            active.push(try start(model, q, &cache, waiting.remove(0), need));
        }
        reserved -= release_finished(&active, &cache);
        if active.is_empty() { continue; }

        // One step: each active job gets its next token.
        val logits = try forward(model, q, &cache, active.map(fn(a) => a.next), active.map(fn(a) => a.seq));
        val tokens = try choose(q, logits, active.map(fn(a) => a.sampling()));
        mut i = 0;
        for mut a in active {
            a.accept(tokens[i]);
            i += 1;
        }
        reserved -= release_finished(&active, &cache);
    }
}
```

Each turn of the loop does three things:

1. **Takes new jobs.** It waits only when it has nothing else to do. Otherwise it takes what is already in the channel, without waiting, and goes on generating.
2. **Starts jobs while they fit.** A job is started only when the cache can hold its prompt *and* every token it may generate. A job that has started can therefore never run out of memory halfway through an answer. Jobs that don't fit wait their turn in order, so a long request can't be overtaken forever by short ones.
3. **Runs one step for every active job together**, then gives the cache space of finished jobs back.

New jobs join between steps, and finished jobs leave between steps, so the batch changes continuously. A short answer doesn't wait for a long one in the same batch to finish.

`start` reads the job's prompt, in one pass, and chooses its first token. Reading a prompt takes longer than one step, so while it runs, the other jobs wait for it; long prompts can be read in pieces between steps (see [where to go next](#where-to-go-next)).

### Choosing the next token

```tsootr file=src/gen/generator.tsr
/// The next token of each row of `logits`, with each job's own settings.
fn choose(q: Queue, logits: Tensor<Float32>, sampling: List<Sampling>) -> List<Int32> fails GpuError {
    mut picked: List<Tensor<Int32>> = [];
    for (i, s) in sampling.enumerate() {
        val row = logits.slice(0, i..i + 1);
        picked.push(if s.temperature == 0.0 {
            try ops.argmax(q, row)
        } else {
            try ops.sample(q, row, SampleParams { temperature: s.temperature, top_p: s.top_p }, seed: s.seed)
        });
    }
    // The first download waits for the GPU; the others find their results ready.
    mut tokens: List<Int32> = [];
    for t in picked {
        tokens.push((try t.download())[0]);
    }
    tokens
}
```

- **Temperature 0** always takes the token with the highest score (`argmax`): the same prompt gives the same text.
- **A higher temperature** turns the scores into probabilities and draws a token at random: text varies between runs, and reads less mechanically. `top_p` leaves out the unlikely tokens before drawing ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#choosing-the-next-token)).
- **The seed comes from the request handler**, which draws it with `Rand`, and changes at each token. A job's text depends only on its prompt, settings and seed, which makes a reported answer reproducible.
- **`download` is where the CPU waits.** Everything before it was only queued. Waiting suspends the generator task, not a thread, so the server keeps handling requests meanwhile ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#queues-and-launches)).

### From bytes to text

The model writes one byte per step, but a character such as `é` takes two bytes in UTF-8, and `🙂` four. Sending a half character would give the client invalid text, so each job decodes its bytes and sends only whole characters:

```tsootr file=src/gen/text.tsr
impl Utf8Decoder {
    /// The text that `b` completes, if any. A byte sequence that can't be
    /// UTF-8 becomes the replacement character "\u{FFFD}" (�).
    fn push(mut self, b: Byte) -> Option<Str> {
        self.pending.push(b);
        val need = char_len(self.pending[0]);
        if need > 0 && self.pending.len() < need {
            return none;                                    // wait for the rest
        }
        val text = Str.from_utf8(Bytes.from(self.pending.copy())) catch { _ => "\u{FFFD}" };
        self.pending.clear();
        text
    }
}
```

A model can produce bytes that aren't valid UTF-8. The decoder replaces them with `�` instead of failing, because the client is better served by a visible mark than by a broken stream.

## The HTTP endpoint

```tsootr file=src/web/routes.tsr
/// `POST /v1/generate`: streams the text as Server-Sent Events, a `token`
/// event per piece of text and a `done` event at the end.
fn generate(req: Request, jobs: Sender<Job>, limits: Limits) -> Response fails ApiError, BadRequest with Rand {
    val body = try req.json<GenerateRequest>();
    try check(body, limits);
    // Room for every piece the job can send, so the generator never waits for a slow client.
    val (tx, rx) = channel<Piece>(capacity: body.max_tokens + 2);
    val job = Job {
        prompt: Bytes.from(body.prompt),
        max_tokens: body.max_tokens,
        sampling: Sampling { temperature: body.temperature, top_p: body.top_p, seed: rand.int(0..Int.MAX) },
        out: tx,
    };
    // When the queue is full, answer at once instead of making the client wait.
    jobs.try_send(job) catch {
        Full {} => fail .Busy,
        Closed {} => fail .ShuttingDown,
    };
    Response.sse(fn(mut stream) {
        for piece in rx {
            match piece {
                .Text(text) => try stream.send(Event.text(text).name("token")),
                .Done(finish) => try stream.send(Event.json(finish).name("done")),
            }
        }
    })
}
```

Three decisions in this handler protect the service when it is busy:

- **A full queue is answered with `503` at once.** The jobs channel is bounded ([task](https://github.com/tsootr/lang/blob/main/docs/std/task.md#channels)). When it is full, the GPU already has more work than it can start soon, and making more clients wait only makes every answer later. `try_send` doesn't wait, and the client can retry, or a load balancer can send the request to another instance.
- **The reply channel has room for every piece.** If a client reads slowly, its pieces wait in its own channel. A blocking `send` would stop the generator, and with it every other client in the batch.
- **A client that leaves stops its job.** When the client disconnects, the server cancels the request task ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#server-sent-events)). Its end of the reply channel is dropped, the generator's next `send` to it fails, and `accept` marks the job done. Its cache space is given back after that step.

`check` refuses prompts and settings outside the configured limits with `422`, before anything is queued.

## Starting the service

```tsootr file=src/main.tsr
fn main() -> () fails Error {
    val cfg = try config.load_optional<AppConfig>(file: "tinygen.toml");
    val limits = cfg.limits;
    // A job that could never fit in the cache would wait forever.
    val need = limits.max_prompt + limits.max_tokens;
    guard need <= limits.cache_tokens else { fail StartError.CacheTooSmall(cache: limits.cache_tokens, need: need); }

    val device = try gpu.best();
    log.info("device", ["name": device.name(), "backend": "{device.backend():?}", "memory_mb": device.memory() / 1_000_000]);
    val model = if cfg.model == "builtin:counting" {
        try Model.counting(device)
    } else {
        try Model.load(device, Path.new(cfg.model))
    };
    log.info("model loaded", ["layers": model.config.layers, "dim": model.config.dim]);

    val (jobs, inbox) = channel<Job>(capacity: 4 * limits.max_batch);
    scope {
        // The generator does all the GPU work. If the GPU fails, the scope
        // stops the server too, and the program exits so it can be restarted.
        spawn run_generator(model, inbox, limits);
        val server = try Server.bind(":{cfg.port}");
        try server.serve(web.routes(jobs, limits));
    }
}
```

- **The limits are checked against each other at startup.** If `cache_tokens` couldn't hold the largest request allowed, such a request would wait forever. The program refuses to start instead.
- **The generator and the server run in one scope** ([13](13-concurrency.md)). If the generator fails, for example because the GPU was lost, the scope cancels the server and `main` fails with exit code 1. A service that can't generate shouldn't keep accepting requests, and the system that runs it (a container orchestrator) restarts it.
- **`gpu.best()` picks the GPU.** `TSOOTR_GPU=cuda:1` chooses another one, and `tsootr gpu info` lists what the program would see ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#devices)).

## Testing

The generator is tested by sending it jobs, on the CPU, with the counting model:

```tsootr file=src/gen/gen_test.tsr
/// Sends one job per prompt to a generator running the counting model, and
/// returns what each job received. The generator stops when the jobs are
/// done, because the channel is closed after the last one.
fn generate_all(prompts: List<Bytes>, max_tokens: Int, limits: Limits = LIMITS) -> List<List<Piece>> fails Error {
    using Gpu = CpuGpu.new() {
        val model = try Model.counting(try gpu.best());
        val (jobs, inbox) = channel<Job>(capacity: 8);
        mut outputs: List<Receiver<Piece>> = [];
        for p in prompts {
            val (tx, rx) = channel<Piece>(capacity: max_tokens + 2);
            try jobs.send(Job { prompt: p.copy(), max_tokens, sampling: GREEDY, out: tx });
            outputs.push(rx);
        }
        jobs.close();
        try run_generator(model, inbox, limits);
        mut received: List<List<Piece>> = [];
        for rx in outputs {
            mut pieces: List<Piece> = [];
            for piece in rx { pieces.push(piece); }
            received.push(pieces);
        }
        received
    }
}
```

The jobs are queued before the generator starts, and the channel is closed, so `run_generator` processes them all and returns. The test needs no second task and no timing. Then each scheduling rule gets a test:

```tsootr file=src/gen/gen_test.tsr
test "jobs generated together don't mix" {
    val got = try generate_all([b"a", b"mn", b"0"], max_tokens: 3);
    expect_eq(got.map(texts), ["bcd", "opq", "123"]);
}

test "jobs wait for cache space, then run" {
    // Each job needs 1 + 6 = 7 tokens of cache, and the cache holds 10.
    val small = Limits { cache_tokens: 10, ..LIMITS };
    val got = try generate_all([b"a", b"k", b"u"], max_tokens: 6, limits: small);
    expect_eq(got.map(texts), ["bcdefg", "lmnopq", "vwxyz{{"]);
}
```

The file also tests the end-of-text token, a client that leaves, and the UTF-8 decoder. The endpoint tests run the generator in a task next to a `TestClient`, and read the event stream:

```tsootr file=src/web/routes_test.tsr
test "text is streamed as it is generated" {
    try with_service(fn(app) => {
        val body = GenerateRequest { prompt: "x", max_tokens: 3, temperature: 0.0, top_p: 1.0 };
        val events = app.post_sse("/v1/generate", json: body).take(10);
        expect_eq(events.map(fn(e) => e.event_name()), [some("token"), some("token"), some("token"), some("done")]);
        expect_eq(events.map(fn(e) => e.data()), [
            "y", "z", "{{",
            r"""{"reason":"length","prompt_tokens":1,"generated_tokens":3}""",
        ]);
    });
}
```

```console
$ tsootr test
  ✓ model: the counting model counts, through the KV cache          41 ms
  ✓ model: several sequences in one step                            52 ms
  ✓ model: a missing tensor is named                                 2 ms
  ✓ model: a tensor of the wrong shape is refused before anything …  2 ms
  ✓ gen: a job receives its text, then a summary                    88 ms
  ✓ gen: the model can end the text                                 31 ms
  ✓ gen: jobs generated together don't mix                          70 ms
  ✓ gen: jobs wait for cache space, then run                       190 ms
  ✓ gen: a client that leaves frees its place                       95 ms
  ✓ gen: characters of several bytes are sent whole                  0 ms
  ✓ web: text is streamed as it is generated                        66 ms
  ✓ web: requests outside the limits are refused                     3 ms
12 passed, 0 failed
```

## Speed

- **Batching is the main lever.** With `max_batch = 8`, eight answers are generated in about the time of one, as long as the cache has room for them. Raise `cache_tokens` as far as GPU memory allows: the model's weights and the cache share it.
- **Compressed weights** make each step read less memory: 4-bit weights are read about four times faster than 16-bit ones ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#compressed-weights-qtensor)).
- **Reading a prompt uses matrix units.** Many tokens at once turn the matrix products into the kind of work GPUs do fastest, so a 1,000-token prompt takes far less than 1,000 steps.
- **Recorded launch sequences are not used here.** A `Graph` removes the CPU's cost of queuing each step ([gpu](https://github.com/tsootr/lang/blob/main/docs/std/gpu.md#queues-and-launches)), but it fixes which buffers a step uses, and here the batch changes at every step. A service that wants both can record one graph per batch size.

## Where to go next

- **A real model.** A package that converts a published model to tinygen's format, or a loader for an existing format, and a tokenizer package. Only `~/model` and the two lines that turn text into tokens change.
- **Reading long prompts in pieces** between steps, so that a long prompt doesn't pause the other answers.
- **Several answers to one prompt.** `cache.fork(seq)` gives a new sequence that shares the prompt's cache pages ([gpu-ops](https://github.com/tsootr/lang/blob/main/docs/std/gpu-ops.md#attention)).
- **Stop sequences**, such as ending an answer at a blank line: check the decoded text in `accept`.
- **Metrics**: tokens per second, batch size and queue length with [metrics](https://github.com/tsootr/lang/blob/main/docs/std/metrics.md), to know when to add GPUs.

## Design rationale

- **One owner for the GPU.** The GPU is a shared resource with a fixed amount of memory. Giving one task all the decisions about it (what runs, what fits, what waits) makes those decisions simple, sequential code that can be tested by sending jobs. Request tasks only talk to it through channels, so no lock around the GPU is needed. Inference servers in other ecosystems use the same structure, a scheduler loop with continuous batching.
- **Admission by worst-case memory.** Reserving cache space for every token a job may generate wastes some memory when answers end early. In exchange, a started answer is never interrupted because memory ran out. Schedulers that admit more optimistically must be able to pause and resume sequences, which is a reasonable next step once the simple version is measured.
- **Fail fast when busy.** A bounded queue and an immediate `503` keep waiting times short for the requests that are accepted, and tell load balancers and clients what is happening. An unbounded queue would accept work it can't do in time.
- **A hand-made model for tests.** Tests of the scheduling code need outputs they can predict, and they need to run without a trained model file. A model whose weights are written by hand gives both, while still running every operation of a real one.
