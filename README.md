# The Tsootr book

An ordered path through the language, from a first program to a production web service. Each chapter builds on the ones before it and introduces every term it uses, so the book can be read with no knowledge of any other programming language.

> **Status.** The compiler is being built: it checks, runs and formats programs, and builds them for Linux on x86-64. A large part of the standard library is still missing, so many examples don't run yet ([development plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/development-plan.md)). The outputs of the examples that run are checked by tests; the others were written by hand to show the intended behaviour.

## Learning the language

| # | Chapter | After it, you can… |
|---|---|---|
| 1 | [Getting started](01-getting-started.md) | create a project, run a program, and read the overall shape of Tsootr code |
| 2 | [Basics](02-basics.md) | use variables, numbers, text, comments and the primitive types |
| 3 | [Control flow](03-control-flow.md) | make decisions with `if` and `match`, repeat with loops, and use blocks as values |
| 4 | [Functions](04-functions.md) | write functions with named and default arguments, closures and compile-time parameters |
| 5 | [Structs, variants and tuples](05-structs-and-variants.md) | define your own data types and attach methods to them |
| 6 | [Memory](06-memory.md) | understand who owns each value, when it is copied, moved or borrowed, and when it is freed |
| 7 | [Strings and collections](07-strings-and-collections.md) | work with text, lists, maps and sets, and iterate over them |
| 8 | [Errors and optional values](08-errors.md) | handle missing values and failures with `Option`, `fails`, `try` and `catch`, and design error types |
| 9 | [Traits and generics](09-traits-and-generics.md) | write code that works for many types, and give your types standard behaviour |

## Building programs

| # | Chapter | After it, you can… |
|---|---|---|
| 10 | [Modules and packages](10-modules-and-packages.md) | split a program into files, control visibility, and depend on other packages |
| 11 | [Testing](11-testing.md) | write unit, table, snapshot, property and fuzz tests, and benchmarks |
| 12 | [Capabilities](12-capabilities.md) | declare side effects in signatures and replace them with fakes in tests |
| 13 | [Concurrency and parallelism](13-concurrency.md) | run work at the same time safely with `scope`, `spawn`, channels and `parallel for` |
| 14 | [Building a web service](14-building-a-web-service.md) | build an HTTP API with JSON, SQL, caching, logging and configuration |

## Advanced topics

Read these when you need them.

| # | Chapter | After it, you can… |
|---|---|---|
| 15 | [Metaprogramming](15-metaprogramming.md) | run code at compile time, use reflection, and write derives |
| 16 | [Contracts](16-contracts.md) | state preconditions, postconditions and invariants that the tools check |
| 17 | [Tooling and AI-assisted development](17-tooling-and-ai.md) | use the formatter, linter, diagnostics and editor support, alone or with AI assistants |
| 18 | [Writing libraries](18-writing-libraries.md) | write fast, safe low-level libraries: binary formats, checksums, vector instructions |
| 19 | [GPU programming](19-gpu-programming.md) | write kernels that run on every GPU family and on NPUs, for model inference |

## Projects

Complete programs, built step by step. Each one is in [examples/projects](https://github.com/tsootr/examples/tree/main/projects) with its tests.

| # | Chapter | After it, you can… |
|---|---|---|
| 20 | [A link shortener](20-project-link-shortener.md) | lay out, test and deploy a web service with a database, typed errors, an API key and configuration |
| 21 | [A command-line log analyzer](21-project-log-analyzer.md) | write a terminal tool with subcommands, help, pipes, tables, JSON output and exit codes |
| 22 | [A text generation service](22-project-text-generation.md) | serve a language model from a GPU: batching, memory limits, streaming and back-pressure |

## Elsewhere

- [Language reference](https://github.com/tsootr/lang/blob/main/docs/reference/README.md): the exact rules, grammar, keywords, runtime and tools.
- [Standard library](https://github.com/tsootr/lang/blob/main/docs/std/README.md): every module, type and function.
- [Examples](https://github.com/tsootr/examples/blob/main/README.md): complete programs, one file each.

## Tests

The compiler in [bootstrap](https://github.com/tsootr/bootstrap/blob/main/README.md) tests the examples of the book, and has this repository as a submodule. There are no checks here.

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you choose.
