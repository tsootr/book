# 17. Tooling and AI-assisted development

Tsootr is designed for a world where a lot of code is written, reviewed and refactored by humans and AI agents together. This affects both the language (covered in earlier chapters) and the tools, which are all part of the single `tsootr` binary.

## Principles for an AI-ready language

| Principle | How Tsootr applies it |
|---|---|
| **One obvious way** | No overloading, no inheritance, one loop construct per purpose, one error mechanism, canonical formatting. Models produce idiomatic code more reliably when there is less to choose from. |
| **Local reasoning** | No aliasing (value semantics), explicit `&` at mutation sites, explicit effects (`with`), no globals, fully annotated signatures. You can understand a function from its body and the signatures it calls. |
| **Errors the compiler can catch** | Exhaustive `match`, no null, no data races, unused results are errors, injection-safe templates. These mistakes are typical of generated code, and here they fail at compile time instead of in production. |
| **Unambiguous grammar** | Context-free, LL-friendly (one bounded lookahead rule, for type arguments), no significant indentation, explicit `;` terminators (newlines are whitespace, so code survives copy-paste, reflowing and streaming), a deterministic rule for `<…>` type arguments (no turbofish, no name-lookup-dependent parsing), and `[ ]` never means generics. Partial and streamed code still parses predictably. |
| **Machine-readable everything** | Diagnostics, test results, docs and the symbol index all have stable JSON output. |
| **Fast feedback loops** | Fast debug compiles, incremental checking, `tsootr check` in milliseconds for a single file, deterministic tests. |
| **Grep-ability** | Keywords mark the important operations: `try`, `fail`, `spawn`, `&` (mutation), `.copy()` (cost), `using` (wiring), `panic(` (deliberate crash, with a reason). There is no single-character unwrap to hide a crash. |

## Formatter: `tsootr fmt`

- It is deterministic and has **no configuration**.
- It is idempotent, and a change to one line produces a minimal diff.
- It sorts and groups imports.
- `tsootr fmt --check` is meant for CI.

## Diagnostics

Every diagnostic has a **stable code**, a primary location, optional secondary locations, an explanation and, where possible, **machine-applicable fix-its**.

```
error[E0302]: `names` is used later (line 4)
  --> src/team.tsr:3:23
   |
 3 |     val team = Team { names }
   |                       ^^^^^ moved here
 4 |     println("{names}")
   |               ----- used later here
   = help: write `names.copy()` to keep an independent copy
   = fix: replace `names` (3:23) with `names: names.copy()`
```

`tsootr check --format json` prints the same information as structured data, one object per line. Spread over several lines for reading, the error above is:

```json
{
  "code": "E0302",
  "severity": "error",
  "message": "`names` is used later (line 4)",
  "primary": {"file": "src/team.tsr", "line": 3, "col": 23, "label": "moved here"},
  "secondary": [{"file": "src/team.tsr", "line": 4, "col": 15, "label": "used later here"}],
  "help": ["write `names.copy()` to keep an independent copy"],
  "notes": [],
  "fixes": [{"title": "copy explicitly", "edits": [{"file": "src/team.tsr", "range": [[3,23],[3,28]], "text": "names: names.copy()"}]}],
  "docs": "https://lang.tsootr.org/errors/E0302"
}
```

- `tsootr explain E0302` prints a longer explanation with examples of wrong and corrected code, offline.
- `tsootr fix` (*planned*) applies every machine-applicable fix.
- The compiler **stops guessing early**: after an error it does not cascade into dozens of follow-up errors. Each reported error is meant to be a real problem.

## Language server

*Planned.* `tsootr lsp` implements the Language Server Protocol (LSP), the standard way editors talk to language tools, with completion, hover (which shows conventions and capabilities), go-to-definition, find references, rename, inlay hints (inferred types, `move`/`copy` points), code actions (fix-its), semantic tokens, and test and benchmark code lenses.

Agent-oriented extensions over the same server:

- `tsootr query` answers structured questions about the codebase, e.g. `tsootr query 'callers(myapp/users.find)'` (queries use full package names: `~` exists only inside source files), `tsootr query 'implementors(Notes)'`, `tsootr query 'uses-capability(Net)'`.
- `tsootr context <symbol>` prints a compact, token-efficient summary of a symbol: its signature, doc comment, capabilities, the signatures of its direct dependencies and its tests. It is meant to be pasted into model prompts.
- `tsootr doc --format md|json` generates documentation, with doc-tested examples.

## Contracts

Contracts are reusable, named, pure predicates (`contract positive(n: Int) = n > 0`) used in `requires`, `ensures` and `invariant` clauses. Their semantics are specified in [16 — Contracts](16-contracts.md). Here is why they matter for tooling and AI-assisted development:

```tsootr fragment
contract valid_transfer(from: Account, to: Account, amount: Money) {
    positive(amount.cents);
    from.currency == to.currency  else "currency mismatch";
}

fn transfer(mut from: Account, mut to: Account, amount: Money) -> ()
    fails TransferError
    requires valid_transfer(from, to, amount)
    ensures  from.balance + to.balance == old(from.balance + to.balance)
{ ... }
```

- **Specification for generated code.** A model asked to implement `transfer` gets a precise, machine-checked target. `tsootr context transfer` (*planned*) includes the contracts.
- **Free test oracles.** Property tests and fuzzers use `requires` to filter inputs and `ensures` to judge outputs ([16](16-contracts.md#contracts-and-testing)), so an AI-written change that breaks a contract fails right away, with clause-level blame.
- **Checked in debug builds, tests and fuzzing.** Release builds check nothing, and `--contracts=all|export|none` chooses the checks of the others. Because contracts are pure, removing them never changes behaviour.
- **Shared specs for fakes.** Contracts on capability trait methods bind both the production implementation and the test fakes ([16](16-contracts.md#contracts-on-trait-methods)).

## Reviewing a rewrite

AI assistants often rewrite code that already works, to simplify it or make it faster. The result usually looks right, and the tests usually pass, but neither shows that the behaviour is the same. `tsootr equiv` (*planned*) compares each changed function with its earlier version on generated inputs and prints an input for which they differ ([11](11-testing.md#checking-that-behaviour-did-not-change)).

This changes what the reviewer has to do. Instead of reading every line for a subtle change, they read a short list of differences and decide which were intended, then look at the functions reported as not checked. An agent can do the first pass itself: run `tsootr equiv --json`, fix the differences it didn't intend, and explain the others.

It works without extra annotations because of rules the language already has: a signature names every side effect (`with`), parameters are the only values a function can change (`mut`), and there is no global state. So the compiler knows what to supply to a function and what to compare afterwards.

## Lints

Lints are part of `tsootr check`. Lints have stable names and three levels (`allow`, `warn`, `deny`), set in `tsootr.toml` under `[lints]`. The exact rules are in the [reference](https://github.com/tsootr/lang/blob/main/docs/reference/L0115.md). Setting the level of a lint marked *planned* is an error until it is built.

| Lint | Default | Catches |
|---|---|---|
| `unread-variable` | warn | a variable that nothing reads |
| `deprecated` | warn | a use of something with `@deprecated("…")` |
| `unused-label` | warn | a loop label that no `break`/`continue` uses |
| `prefer-val` | warn | a `mut` variable never reassigned or mutated: use `val` |
| `needless-catch` | warn | a `catch` after something that can't fail |
| `needless-try` | warn | a `try` before something that can't fail |
| `needless-errdefer` | warn | an `errdefer` in code that can't fail |
| `large-plain` | deny | `@derive(Plain)` on types over 64 bytes |
| `committed-only` | deny (CI) | `@only` on tests |
| `unchecked-block` | warn | a `bench` or `fuzz` block, whose content isn't checked or run yet |
| `dead-store` | warn | a value overwritten before it was ever read (*planned*) |
| `panic-on-absence` | warn | `?? panic(…)` outside `main` and tests (*planned*) |
| `unnamed-literal-arg` | warn | `f(x, true, 3)` with more than 2 parameters: use `f(x, deep: true, limit: 3)` |
| `lock-across-io` | warn | blocking I/O while holding a `Mutex` (*planned*) |
| `export-error-type` | warn | public functions of a library that `fails Error` |
| `float-money` | warn | a `Float` field, parameter or column named like an amount (`price`, `amount`, `total`, `balance`, `cost`, `tax`): suggests `Decimal` ([math](https://github.com/tsootr/lang/blob/main/docs/std/math.md#decimal)) (*planned*) |
| `gpu-unproven-write` | warn | a write in a `@kernel` that the compiler can't prove free of races between GPU threads; checked at run time by `CpuGpu` in tests ([19](19-gpu-programming.md#races-between-gpu-threads)) (*planned*) |
| `secret-branch` | warn | a value of an `@secret` type used in a condition or as an index: use `std/crypto/ct` ([crypto](https://github.com/tsootr/lang/blob/main/docs/std/crypto.md#constant-time-operations)) (*planned*) |
| `raw-archive` | warn | `archive.raw_tar_writer` outside tests: it can produce archives that are unsafe to extract (*planned*) |
| `raw-html` | warn | `Html.raw(…)`: unescaped HTML, to be reviewed (*planned*) |
| `raw-xml` | warn | `XmlDoc.raw(…)`: unescaped XML, to be reviewed (*planned*) |
| `shadowed-trait-method` | warn | an inherent method with the same name as a method of a trait the type implements (*planned*) |
| `missing-docs` | allow (warn for `export` in libraries) | undocumented public items (*planned*) |
| `ambiguous-angle` | warn | `f(a < b, c > (d))`, which is read as a call with type arguments (*planned*) |

## Conventions for AI agents (`AGENTS.md`)

*Planned.* `tsootr new --service` creates an `AGENTS.md` that tells AI coding agents how to work on the project:

```markdown
- Build/check: `tsootr check --format json`
- Test: `tsootr test --json` (use `--seed` from failures to reproduce)
- Format: `tsootr fmt` (never hand-format)
- Apply compiler fix-its with `tsootr fix` before editing by hand
- Prefer adding a `test` block next to the code you change
- After a refactor: `tsootr equiv --json`; explain every difference and every function not checked
- Side effects must go through capabilities; never add global state
```

## Editor and CI integration

*Planned.*

- `tsootr ci` runs `fmt --check`, `check`, `lint`, `test --deterministic`, `audit` and `build --release`, with output tuned for CI logs (GitHub Actions annotations, JUnit XML).
- `tsootr watch` re-runs `check`/`test` on save.
- `tsootr repl` is a REPL for experiments. It compiles expressions incrementally with the debug backend.

## Design rationale

- Most of the "AI-friendly" properties are simply good language design taken seriously: explicitness, locality, a single idiom and good errors. They help humans just as much.
- Machine-readable interfaces (JSON diagnostics, `query`, `context`) are cheap to provide when they are designed in from the start, and they turn the compiler into a reliable tool for agents rather than something whose output they have to screen-scrape.
