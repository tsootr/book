# 21. Project: a command-line log analyzer

Not every program is a server. Developers and operators also need small tools that run in a terminal, read some files, print a result and stop. This chapter builds one: **logstat**, which reads the access logs of a web service, such as the link shortener of [chapter 20](20-project-link-shortener.md), and answers the questions people ask during an incident. How many requests failed? Which paths are slow?

A good command-line tool does more than compute the right numbers. It reads files or standard input, so it fits in a pipeline. It prints aligned, coloured tables for a person and plain columns or JSON for another program. It explains itself with `--help`, and it uses exit codes that scripts can test. By the end of the chapter you will be able to write such a tool and test all of that, including what it prints in a terminal, without running it by hand.

<!-- project: examples/projects/logstat -->

> The complete project is in [examples/projects/logstat](https://github.com/tsootr/examples/tree/main/projects/logstat). Each code block below is part of one of its files, named above the block.

What you need: chapters 1 to 12. The project uses [std/cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md) for the command line, [std/term](https://github.com/tsootr/lang/blob/main/docs/std/term.md) for output, and [std/math/stats](https://github.com/tsootr/lang/blob/main/docs/std/math.md#statistics-stdmathstats) for percentiles.

## What you will build

```console
$ logstat summary access.log
requests  12408
errors    31 (0.2 %)
statuses  2xx 1890 · 3xx 10377 · 4xx 110 · 5xx 31
time      p50 0.6 ms · p95 4.1 ms · p99 38.2 ms

$ logstat top -n 3 access.log
Path        Requests  Errors  p95 ms
/docs           8012       0     0.5
/api/links      1204      31    44.0
/release        1102       0     0.5

$ kubectl logs shorty-7d9f | logstat check --max-errors 1
ok: 0.2 % of 12408 requests failed
```

| Command | What it prints |
|---|---|
| `logstat summary [files…]` | the number of requests and errors, the requests per status class, and response time percentiles |
| `logstat top [files…] [-n 10]` | the paths with the most requests, with their errors and response time |
| `logstat check [files…] [--max-errors 1.0]` | `ok` and exit code 0, or an error and exit code 1 when more than the given percentage of requests failed |

Every command reads standard input when no file is given, and accepts `--prefix /api` (only paths that start with it) and `--format json`.

## Creating the project

```console
$ tsootr new logstat
```

```text
logstat/
├── tsootr.toml
└── src/
    ├── main.tsr            the command line and `run`              (module ~)
    ├── main_test.tsr
    ├── logs/               reading log lines                       (module ~/logs)
    │   ├── request.tsr
    │   └── logs_test.tsr
    └── report/             computing and printing the results      (module ~/report)
        ├── report.tsr
        ├── print.tsr
        └── report_test.tsr
```

The modules follow the steps of the program: read the lines, compute the numbers, print them. `main.tsr` connects the steps to the command line.

## Reading a log line

The service writes one JSON object per line. `http.middleware.access_log()` writes one for each request ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#middleware)):

```text
{"time":"2026-03-01T09:31:12.408Z","level":"info","msg":"request","method":"GET","path":"/docs","status":302,"duration_ms":0.4,"request_id":"01JNM8Q4"}
```

The same log has other lines too (`"msg":"listening"`, `"msg":"migration applied"`). logstat needs only the requests:

```tsootr file=src/logs/request.tsr
/// One request, read from one line of an access log.
@derive(Copy, Eq, Debug)
export(package) struct Request {
    method: Str,
    path: Str,
    status: Int,
    duration_ms: Float,
}

/// The fields of a log line that logstat reads; the others are ignored.
/// The defaults let lines of other records decode too, so that `msg`
/// can tell them apart.
@derive(Data)
struct Line {
    msg: Str,
    method: Str = "",
    path: Str = "",
    status: Int = 0,
    duration_ms: Float = 0.0,
}

/// The request a log line records, or `none` for any other line.
export(package) fn parse_line(line: Str) -> Option<Request> {
    val l = json.decode<Line>(line) catch { _ => return none };
    guard l.msg == "request" else { return none; }
    Request { method: l.method, path: l.path, status: l.status, duration_ms: l.duration_ms }
}
```

- **Two types for two jobs.** `Line` is the shape of the input, with defaults for fields that other records don't have. `Request` is what the rest of the program works with, and every one of its fields is meaningful. `Line` stays private to the module.
- **Unknown keys are ignored** when decoding ([json](https://github.com/tsootr/lang/blob/main/docs/std/json.md)): `time`, `level` and `request_id` don't need fields. A newer version of the service can add fields without breaking logstat.
- **A line that isn't JSON is not an error here.** Log files contain the odd truncated or foreign line. `parse_line` returns `none`, and the caller counts it.

The tests show each kind of line:

```tsootr file=src/logs/logs_test.tsr
val GET_DOCS = r"""{"time":"2026-03-01T09:31:12.408Z","level":"info","msg":"request","method":"GET","path":"/docs","status":302,"duration_ms":0.4,"request_id":"01JNM8Q4"}""";

test "a request line is read" {
    expect_eq(parse_line(GET_DOCS), some(Request { method: "GET", path: "/docs", status: 302, duration_ms: 0.4 }));
}

test "other lines are not requests" {
    expect_eq(parse_line(r"""{"time":"2026-03-01T09:30:00.002Z","level":"info","msg":"listening"}"""), none);
    expect_eq(parse_line("GET /docs 302"), none);
    expect_eq(parse_line(""), none);
}
```

The sample lines are raw strings, `r"""…"""`: braces and quotes are written as they are, without escapes or interpolation, which suits JSON pasted from a real log ([02](02-basics.md#strings-quick-tour)). Where a test needs a value inside the text, as in `"{GET_DOCS}\nnot json\n"` below, it uses an ordinary string.

## Reading files and standard input

```tsootr file=src/logs/request.tsr
/// The requests found in the inputs, and how many lines weren't requests.
export(package) struct Requests {
    items: List<Request>,
    skipped: Int,
}

impl Requests {
    fn add(mut self, line: Str) -> () {
        if parse_line(line) is some(r) {
            self.items.push(r);
        } else if !line.trim().is_empty() {
            self.skipped += 1;
        }
    }
}

/// Reads every file in order, or standard input when `files` is empty.
/// Lines are read one at a time, so a file never has to fit in memory as text.
export(package) fn read(files: List<Path>) -> Requests fails FsError, IoError, Utf8Error with Fs, Stdio {
    mut out = Requests { items: [], skipped: 0 };
    if files.is_empty() {
        mut input = io.stdin();
        while try input.read_line() is some(line) { out.add(line); }
    }
    for path in files {
        mut file = try File.open(path);
        while try file.read_line() is some(line) { out.add(line); }
    }
    out
}
```

- **Standard input when there are no files** is what makes `kubectl logs … | logstat check` work. Tools that follow this convention can be combined freely.
- **`read_line()` reads as the loop asks.** The text of a 2 GB log is never in memory at once; only the requests are kept ([fs](https://github.com/tsootr/lang/blob/main/docs/std/fs.md#file)).
- **The signature lists exactly what can fail:** a missing file (`FsError`), a read error (`IoError`), or bytes that aren't UTF-8 text (`Utf8Error`). It also says the function reads files and standard input (`with Fs, Stdio`), and nothing else.

The tests give `read` an in-memory file system and fake standard input:

```tsootr file=src/logs/logs_test.tsr
test "files are read in order, and unreadable lines are counted" {
    val files = MemFs.with_files([
        "a.log": "{GET_DOCS}\nnot json\n",
        "b.log": GET_DOCS.replace("/docs", "/api/links"),
    ]);
    using Fs = files, Stdio = CaptureStdio.new() {
        val reqs = try read(["a.log", "b.log"]);
        expect_eq(reqs.items.map(fn(r) => r.path), ["/docs", "/api/links"]);
        expect_eq(reqs.skipped, 1);
    }
}

test "without files, standard input is read" {
    using Fs = MemFs.new(), Stdio = CaptureStdio.new(stdin: "{GET_DOCS}\n\n{GET_DOCS}\n") {
        val reqs = try read([]);
        expect_eq(reqs.items.len(), 2);
        expect_eq(reqs.skipped, 0);                  // empty lines don't count
    }
}
```

## Computing the report

```tsootr file=src/report/report.tsr
/// The numbers `logstat summary` prints.
@derive(Data, Eq, Debug)
export(package) struct Summary {
    requests: Int,
    /// Requests answered with a `5xx` status: the service failed.
    errors: Int,
    /// The number of requests for each status class: `"2xx"`, `"3xx"`, `"4xx"`, `"5xx"`.
    by_class: Map<Str, Int>,
    p50_ms: Float,
    p95_ms: Float,
    p99_ms: Float,
}

impl Summary {
    /// The share of failed requests, in percent.
    fn error_rate(self) -> Float => 100.0 * Float(self.errors) / Float(self.requests);
}

export(package) fn summarize(reqs: List<Request>) -> Summary fails stats.EmptyInput {
    val times = reqs.map(fn(r) => r.duration_ms);
    mut by_class: Map<Str, Int> = ["2xx": 0, "3xx": 0, "4xx": 0, "5xx": 0];
    for r in reqs {
        val class = "{r.status / 100}xx";
        by_class[class] = by_class.get_or(class, 0) + 1;
    }
    Summary {
        requests: reqs.len(),
        errors: reqs.count(fn(r) => r.status >= 500),
        by_class,
        p50_ms: try stats.percentile(times, 50.0),
        p95_ms: try stats.percentile(times, 95.0),
        p99_ms: try stats.percentile(times, 99.0),
    }
}
```

**Why percentiles and not the average.** Response times are uneven: most requests are fast and a few are very slow. An average mixes the two and describes neither. The 95th percentile, "p95", is the time that 95 % of requests stay under; p99 shows the slow tail that some users meet. `stats.percentile` computes them ([math](https://github.com/tsootr/lang/blob/main/docs/std/math.md#statistics-stdmathstats)).

**An empty input fails.** A percentile of no values doesn't exist, and `error_rate` would divide by zero. `summarize` fails with `EmptyInput` instead of returning numbers that mean nothing, and the type system makes every caller decide what to do about it.

`Summary` derives `Data`, so `--format json` prints it with `json.encode` and no extra code.

The busiest paths:

```tsootr file=src/report/report.tsr
/// The `limit` paths with the most requests, the busiest first.
export(package) fn top_paths(reqs: List<Request>, limit: Int) -> List<PathStats> {
    mut rows: List<PathStats> = [];
    for (path, group) in reqs.group_by(fn(r) => r.path) {
        rows.push(PathStats {
            path,
            requests: group.len(),
            errors: group.count(fn(r) => r.status >= 500),
            // A group always has at least one request, so this can't fail.
            p95_ms: stats.percentile(group.map(fn(r) => r.duration_ms), 95.0) catch { _ => 0.0 },
        });
    }
    rows.sort_by_key(fn(r) => r.path);
    rows.sort_by_key(fn(r) => -r.requests);     // the sort is stable: equal counts stay in path order
    rows.truncate(limit);
    rows
}
```

Sorting twice gives a complete order. The second sort decides by request count, and because sorting is *stable* (equal items keep their order, [list](https://github.com/tsootr/lang/blob/main/docs/std/list.md#modifying-mut-lists)), paths with the same count stay in the alphabetical order of the first sort. The output is then the same on every run, which tests and readers both need.

## The command line

The commands are a variant, and each command's options are a struct. `@derive(Cli)` turns them into a parser and a help text ([cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md)):

```tsootr file=src/main.tsr
/// logstat: summaries of the access logs of a Tsootr web service.
@derive(Cli, Eq, Debug)
@cli(version: "0.1.0")
export(package) variant Command {
    /// Requests, errors and response times.
    Summary(Input),
    /// The paths with the most requests.
    Top(TopArgs),
    /// Fails when too many requests failed: for scripts and monitoring.
    Check(CheckArgs),
}

/// The options every command takes.
@derive(Cli, Eq, Debug)
export(package) struct Input {
    /// Log files to read; standard input when none is given.
    @cli(positional) files: List<Path> = [],
    /// Only requests whose path starts with this.
    prefix: Option<Str>,
    /// Output format: table (for people) or json (for other programs).
    format: Format = .Table,
}

@derive(Eq, Debug)
export(package) variant Format { Table, Json }

@derive(Cli, Eq, Debug)
export(package) struct TopArgs {
    @cli(flatten) input: Input,
    /// How many paths to show.
    @cli(short: 'n') limit: Int = 10,
}
```

- **Each case is a subcommand**: `Summary` is `logstat summary`.
- **Each field is an option** named after the field (`--prefix`, `--format`), or a positional argument with `@cli(positional)`. A `List` positional takes every remaining argument, so `logstat summary a.log b.log` works.
- **`@cli(flatten)`** adds the options of `Input` to `top` and `check`, so the three commands accept the same options without repeating them.
- **A variant without data, such as `Format`, is an option value**: `--format json`.
- **The doc comments are the help text.** Documentation and help can't disagree, because they are the same text:

```console
$ logstat top --help
The paths with the most requests.

Usage: logstat top [options] [files...]

Arguments:
  [files...]  Log files to read; standard input when none is given.

Options:
      --prefix <prefix>  Only requests whose path starts with this.
      --format <format>  Output format: table (for people) or json (for other programs). [default: table]
  -n, --limit <limit>    How many paths to show. [default: 10]
  -h, --help             Print help
```

A test keeps the help text under review with a snapshot, so a change to it shows up in the change you are reviewing ([11](11-testing.md)):

```tsootr file=src/main_test.tsr
test "the help text is reviewed" {
    expect_snapshot(cli.help<Command>(["top"]));
}
```

## `main`, `run` and exit codes

```tsootr file=src/main.tsr
fn main() -> () fails Error {
    try run(cli.parse_or_exit<Command>())
}

/// Runs one command. `main` only parses the command line, so tests can
/// call `run` with the capabilities they choose.
export(package) fn run(cmd: Command) -> () fails Error with Fs, Stdio {
    match cmd {
        .Summary(input) => {
            val reqs = try load(input);
            val summary = try summarize(reqs);
            match input.format {
                .Table => report.print_summary(summary, reqs.skipped),
                .Json => println(json.encode(summary, pretty: true)),
            }
        }
        .Top(args) => {
            val reqs = try load(args.input);
            val rows = report.top_paths(reqs.items, args.limit);
            match args.input.format {
                .Table => report.print_top(rows),
                .Json => println(json.encode(rows, pretty: true)),
            }
        }
        .Check(args) => {
            val summary = try check(try load(args.input), args.max_errors);
            println("ok: {summary.error_rate():.1} % of {summary.requests} requests failed");
        }
    }
}
```

`main` is two lines on purpose. Everything else is in `run`, which takes the parsed command and states its capabilities, so tests call it directly with a fake file system and captured output.

The exit code tells a script what happened, without reading the output ([runtime](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#runtime--the-end-of-a-program)):

| Code | When | Example |
|---|---|---|
| 0 | the command succeeded | `logstat check` found few errors |
| 1 | `run` failed: the error is printed on standard error | a missing file, too many errors for `check` |
| 2 | the command line is wrong: `parse_or_exit` prints the problem and a usage line | `logstat top --limit many` |

```console
$ logstat check --max-errors 0.1 access.log; echo "exit code $?"
error: 0.2 % of requests failed, more than the 0.1 % allowed
exit code 1

$ logstat summary missing.log; echo "exit code $?"
error: reading the logs
caused by: missing.log: no such file or directory
exit code 1

$ logstat sumary; echo "exit code $?"
error: unknown command "sumary"; did you mean "summary"?
Usage: logstat <command>
exit code 2
```

`check` is a function of its own, so its rule can be tested without the command line:

```tsootr file=src/main.tsr
/// The summary, or an error when more than `max_errors` percent of the requests failed.
export(package) fn check(reqs: Requests, max_errors: Float) -> Summary fails ReportError {
    val summary = try summarize(reqs);
    guard summary.error_rate() <= max_errors else {
        fail .TooManyErrors(rate: summary.error_rate(), max: max_errors);
    }
    summary
}
```

A deployment script can now stop a rollout when the new version fails too often: `logstat check --max-errors 1 new.log || rollback`.

## Output for people and for programs

```tsootr file=src/report/print.tsr
export(package) fn print_summary(s: Summary, skipped: Int) -> () with Stdio {
    val errors = "{s.errors} ({s.error_rate():.1} %)";
    term.println(term"requests  {s.requests}");
    term.println(term"errors    {if s.errors == 0 { errors.green() } else { errors.red() }}");
    term.println(term"statuses  2xx {s.by_class["2xx"] ?? 0} · 3xx {s.by_class["3xx"] ?? 0} · 4xx {s.by_class["4xx"] ?? 0} · 5xx {s.by_class["5xx"] ?? 0}");
    term.println(term"time      p50 {s.p50_ms:.1} ms · p95 {s.p95_ms:.1} ms · p99 {s.p99_ms:.1} ms");
    if skipped > 0 {
        term.eprintln(term"{"warning:".yellow()} {skipped} lines were not request records");
    }
}

export(package) fn print_top(rows: List<PathStats>) -> () with Stdio {
    mut t = Table.new(["Path", "Requests", "Errors", "p95 ms"])
        .align(1, .Right).align(2, .Right).align(3, .Right)
        .max_width(0, 60);
    for r in rows {
        t.row([r.path, r.requests.to_str(), r.errors.to_str(), "{r.p95_ms:.1}"]);
    }
    term.print_table(t);
}
```

`std/term` decides what the output looks like from where it goes ([term](https://github.com/tsootr/lang/blob/main/docs/std/term.md)):

- **In a terminal**, the error count is green or red, and the table is aligned and fitted to the window width.
- **Into a pipe or a file**, colours are left out and the table becomes tab-separated columns, which `cut`, `sort` and `awk` read: `logstat top access.log | sort -t$'\t' -k3 -n -r` sorts by errors.
- **Warnings go to standard error**, so they reach the person at the terminal without mixing into the data that the next program reads.
- **`--format json`** is for programs that need structure, such as a monitoring job or a dashboard.

## Testing the whole program

A helper runs logstat as a user would, on a sample log, and returns what it printed:

```tsootr file=src/main_test.tsr
/// Runs logstat with `args` on a file `access.log` holding `sample_log()`,
/// and returns what it printed. `terminal` makes it believe it writes to a terminal.
fn logstat(args: List<Str>, terminal: Bool = false) -> Str fails Error {
    val io = CaptureStdio.new(terminal: if terminal { some(TermSize(80, 24)) } else { none });
    using Fs = MemFs.with_files(["access.log": sample_log()]), Stdio = io {
        try run(try cli.parse_from<Command>(args));
    }
    io.stdout()
}
```

With it, a test reads like the console sessions at the start of the chapter. The sample log has 100 requests whose times are chosen so that the percentiles are round numbers:

```tsootr file=src/main_test.tsr
test "summary" {
    expect_eq(try logstat(["summary", "access.log"]), """
        requests  100
        errors    2 (2.0 %)
        statuses  2xx 8 · 3xx 90 · 4xx 0 · 5xx 2
        time      p50 5.5 ms · p95 20.0 ms · p99 900.0 ms
        """);
}

test "piped, top prints tab-separated columns" {
    expect_eq(try logstat(["top", "access.log"]), "Path\tRequests\tErrors\tp95 ms\n/docs\t90\t0\t9.5\n/api/links\t10\t2\t900.0\n");
}

test "in a terminal, top prints an aligned table" {
    expect_eq(try logstat(["top", "access.log"], terminal: true), """
        Path        Requests  Errors  p95 ms
        /docs             90       0     9.5
        /api/links        10       2   900.0
        """);
}
```

Both forms of output are tested, because both are part of what the tool promises. The other test files check the parser, the reading of lines, and `check`.

## Installing

A release build is in `target/release/logstat`. `--target` with other systems than Linux on x86-64 is *planned*.

```console
$ tsootr build --release
$ cp target/release/logstat ~/.local/bin/
```

The program is one file with no dependencies, so copying it is the whole installation. To build it for other systems, add `--target`: `linux-arm64`, `macos-arm64`, `windows-x64` ([CLI](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#the-tool)).

## Where to go next

- **A progress bar** for large files: `ProgressBar.bytes(size)` wraps the file reader and draws on standard error ([term](https://github.com/tsootr/lang/blob/main/docs/std/term.md#progress-bars-and-spinners)). It is only shown in a terminal.
- **Constant memory.** `summary` keeps every request to compute percentiles. For very large logs, keep only the times in a list of `Float`, or count them in buckets with `stats.histogram`.
- **Using every core.** Parse lines in batches with `parallel for` ([13](13-concurrency.md#data-parallelism-parallel-for)); each batch fills its own `Requests`, and the results are combined at the end.
- **`--since 1h`**, to look only at recent requests: decode the `time` field as a `Time` and compare it with `Time.now() - 1h` ([time](https://github.com/tsootr/lang/blob/main/docs/std/time.md)). The command then needs `Clock`, and tests use `FakeClock`.
- **Shell completion**: a hidden `completions` command that prints `cli.completions<Command>(shell)` ([cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md#functions)).

## Design rationale

- **Commands as types.** A variant of commands and structs of options make the compiler check that every command is handled (`match` must be exhaustive) and that every option has the type its code expects. The help text and the parser come from the same declaration, so they can't disagree. Libraries in several other ecosystems derive parsers the same way.
- **`main` parses, `run` works.** Keeping `main` to parsing and dispatching means the whole program, except `parse_or_exit` itself, runs in tests with fake capabilities. There is no need to start the binary as a separate process to test it.
- **Output decided by destination.** Programs that print colours into files, or aligned columns that scripts must parse, are a common annoyance. Making `std/term` choose by itself puts the right behaviour in every program without each author having to remember it.
- **Distinct exit codes for usage errors.** Code 2 for a wrong command line and 1 for a failed operation follow a long-standing convention of command-line tools, and let a script tell a typo in its own code from a real failure.
