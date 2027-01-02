# 10. Modules and packages

A program soon grows beyond one file, and it uses code written by other people. *Modules* organise your own code into directories with clear boundaries: what is public and what stays private. *Packages* are the unit you publish and depend on, with a version and a lock file that fixes exactly which versions are used. This chapter shows how modules, imports and visibility work, how a package is described in `tsootr.toml`, and how dependencies are chosen and checked.


> The exact rules of this chapter are in the reference: [modules and packages](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#modules). Error codes are explained in [diagnostics](https://github.com/tsootr/lang/blob/main/docs/errors/README.md).

## Modules

Tsootr source files use the `.tsr` extension. **One directory is one module.** All `.tsr` files in a directory belong to the same module and share one namespace, so files are just a way to organise code and don't need to import each other.

```
myapp/
├── tsootr.toml
├── tsootr.lock
├── src/
│   ├── main.tsr    // root module `~` (seen from other packages as `myapp`)
│   ├── routes.tsr  // also the root module `~`
│   ├── users/      // module `~/users` (from other packages: `myapp/users`)
│   │   ├── model.tsr
│   │   ├── repo.tsr
│   │   └── repo_test.tsr
│   └── billing/    // module `~/billing`
│       └── invoice.tsr
└── tests/          // black-box integration tests
    └── api_test.tsr
```

There are no `mod` declarations and no header files. The module path comes from the directory path.

## Imports

```tsootr fragment
import std/net/http;                          // standard library module: use as `http.Server`
import std/json;
import std/net/http.{Request, Response};      // bring these names into scope: use as `Request`
import ~/users;                           // a module of this package: use as `users.find(…)`
import ~/users.{User, UserRepo};
import github.com/acme/stripe as pay;     // another package, under a shorter name: `pay.charge(…)`
```

An import path starts in one of three places:

| Path starts with | Refers to | Example |
|---|---|---|
| `std/` | the standard library, documented in [std/](https://github.com/tsootr/lang/blob/main/docs/std/README.md) | `std/net/http` |
| `~` | the **current package** (its `src/` directory) | `~/users` |
| a package name | another package, listed in `[dependencies]` | `github.com/acme/stripe` |

### Importing your own modules: `~`

Inside a package, `~` stands for the package's own root module, the `src/` directory. A path continues with directory names: `~/users` is `src/users/`, and `~/billing/invoice` is `src/billing/invoice/`. To import names from the root module itself, write `import ~.{Config};`.

The package's name (`myapp`) appears in exactly one place: `name` in `tsootr.toml`. The source code never repeats it. Renaming the package means editing that one line, and no source file changes.

```tsootr compile_fail E1201
// src/billing/invoice.tsr, inside the package named "myapp"
import myapp/users.{User};      // error[E1201]: a package imports its own modules with `~`
                                //   help: write `import ~/users.{User};`
```

Rules:

- Inside a package, its own modules must be imported with `~`. Importing them through the package's name is an error, and `tsootr fix` (*planned*) rewrites such imports.
- Black-box tests in `tests/` also use `~`. Because they live outside `src/`, they see only `export` items, exactly like code in another package. The files of one directory in `tests/` form one module, so a helper in one of them can be used in the others.
- `~` never reaches outside the current package. Other packages, including other packages of the same workspace, are imported by their full name.
- Diagnostics write the modules of your package as you do, with `~`. Generated documentation and `tsootr query` show the full name (`myapp/users.find`), because a reader of those may be looking at several packages at once.
- Paths are always complete: there are no paths relative to the current file (such as "the directory above this one"). Renaming a file, or splitting it into several files of the same directory, never changes its imports, and the same import line means the same module in every file.

**Renaming a package** changes `name` in `tsootr.toml`. Packages that *use* it must update their own imports, which `tsootr fix --rename old=new` (*planned*) does for them.

### Import rules

- Imports appear at the top of a file and apply to that file only.
- There are no glob imports (`.*`). Every name in scope comes from somewhere you can see, which helps readers, grep and AI tools.
- Unused imports are an error.
- Import cycles between modules are a compile error. The message shows the cycle and suggests extracting the shared part.
- The **prelude** is imported implicitly. It contains the built-in types (`Int`, `Str`, `List`, `Map`, `Set`, `Option`, `Result`, `SinglePtr`, `SharedPtr`, `SyncSharedPtr`, …), the core traits, `print`/`println`, `assert`, `panic`, `todo`, `unreachable`, `sleep` and `timeout`, and the lowercase capability modules `fs`, `net`, `env`, `rand` and `log` ([12](12-capabilities.md#two-ways-to-call-a-capability-loginfo-and-loginfo)). See [Built-in types](https://github.com/tsootr/lang/blob/main/docs/reference/README.md#built-in-types) and [std/prelude](https://github.com/tsootr/lang/blob/main/docs/std/prelude.md).
- Your own names hide prelude names: a variable, parameter, function, type or import named `max` or `log` wins in its scope, with no error or warning. Writing `import std/log;` is allowed: it binds the same module and changes nothing.

## Visibility

| Modifier | Visible to |
|---|---|
| *(none)* | the current module (all files in its directory) |
| `export(package)` | the current package |
| `export` | everyone |

`export` is the other side of `import`.

```tsootr
# export opaque struct UserId(Int);
# @derive(Error, Debug) @{ msg: "database error" } export struct DbError {}
# capability trait Db { fn user(self, id: UserId) -> Option<User> fails DbError; }
export opaque struct User {
    id: UserId,
    name: Str,
    password_hash: Str,        // other packages can't read or set a field of an `opaque` struct
}

export fn find(id: UserId) -> Option<User> fails DbError with Db { try Db.user(id) }
fn hash(pw: Str) -> Str { pw }     // private helper (a real one would use std/crypto)
```

Rules:

- An `export` function cannot expose a private type in its signature (an error that says which type).
- Trait implementations have the visibility of the trait and the type together.
- `@internal` on an `export` item hides it from generated docs while keeping it usable. Use it for cross-package internals and treat it as a code smell.
- Fields, methods, functions and constants of a type are as visible as the type. Nothing is written before them.
- `helper` before a member of an exported type keeps it inside the package: `helper fn check(self) -> () { … }`.
- `readonly` and `opaque` say what other packages can do with the fields of a struct ([05](05-structs-and-variants.md#field-visibility)).

Using a field of an `opaque` struct from another package is an error:

```text
fn show(u: User) -> () with Stdio {
    println(u.password_hash);   // error[E1202]: field `password_hash` of `User` can't be used here: `User` is `opaque` outside its package
                                //   help: use a function of `User`
}
```

Its package offers a function for what the caller needs, such as `users.check_password(u, attempt)`.

## Packages

A **package** is a directory with a `tsootr.toml`. It is the unit of versioning and distribution. It contains one library module tree and/or one or more binaries.

```toml
[package]
name = "myapp"
version = "0.3.0"
edition = "2026"            # language edition: allows evolving syntax without breaking old code
license = "MIT"

[dependencies]
"github.com/acme/stripe" = "1.4"
"github.com/tsootr/postgres" = { version = "2.1", features = ["tls"] }

[dev-dependencies]
"github.com/tsootr/testcontainers" = "0.9"

[[bin]]
name = "server"
main = "src/main.tsr"

[[bin]]
name = "migrate"
main = "cmd/migrate/main.tsr"

[build]
release.lto = true
targets = ["linux-x64", "linux-arm64"]
std_features = ["http3"]     # optional parts of the standard library

[gpu]
targets = ["cuda:sm_80", "rocm:gfx1100", "metal", "vulkan", "ascend"]   # GPU and NPU code to include (chapter 19)
```

`[gpu] targets` lists the GPU families whose code is compiled into the program ([19](19-gpu-programming.md#targets)); a package without kernels needs no `[gpu]` section.

A few large, rarely needed parts of the standard library are only compiled when listed in `std_features`: `http3` ([http](https://github.com/tsootr/lang/blob/main/docs/std/http.md)) and `image-avif` (AVIF encoding, [image](https://github.com/tsootr/lang/blob/main/docs/std/image.md#formats)).

### Dependencies

A package can use another one from a directory of the same computer, for example when you split a program into libraries:

```toml
[dependencies]
"acme/shapes" = { path = "../shapes" }
```

The name is the one that the package gives itself in its own `tsootr.toml`. Its modules are imported with it: `import acme/shapes;`, or `import acme/shapes/round.{Circle};` for the directory `src/round/`. You see only what is `export` there. Its tests stay out of your program.

A package without a `path` comes from the network (*planned*):

- Packages are identified by URL-like paths (`github.com/acme/billing`), resolved through a **content-addressed proxy** with a transparency log (`tsootr.sum`-style hashes live in `tsootr.lock`).
- Version selection uses **minimal version selection**: the build always uses the lowest version that satisfies every requirement. It is deterministic, needs no SAT solver, and a new release upstream can't silently change your build.
- Two major versions of the same package may coexist (`stripe` and `stripe/v2` are different packages). Within a major version, there is exactly one copy.
- `tsootr vendor` copies all dependencies into `vendor/` for hermetic builds.
- There are **no build scripts** that run arbitrary code at install time. Code generation happens through `comptime` ([15](15-metaprogramming.md)), which is sandboxed and has no capabilities.
- `tsootr audit --caps` lists the capabilities that a program uses, and the packages that can go round them ([12](12-capabilities.md#the-rights-of-a-program)). `tsootr audit` checks dependencies against an advisory database (*planned*).

### Workspaces

```toml
# tsootr.toml at the repository root
[workspace]
members = ["services/*", "libs/*"]
```

The packages in a workspace share one lock file and one build cache.

## Editions

The `edition` key pins the syntax of a package, its prelude, and which lints are errors. A newer compiler compiles every edition, and packages on different editions link together. `tsootr fix --edition 2028` migrates the code automatically. New names are added to the prelude only by a new edition, and because your own names hide prelude names, even that never breaks code. This lets the language evolve without splitting the ecosystem into old and new code that can't be used together.

## Build model

- **Separate compilation per module**, with a content-hashed cache and incremental rebuilds. Interface hashes mean that changing a function body doesn't recompile dependents in debug builds.
- The order in which declarations appear in a module doesn't matter (no forward declarations).
- One command builds everything: `tsootr build`. There are no separate build scripts or external build tools to learn.

## Design rationale

- **Directory = module** (Go) is the simplest mapping, and it never drifts out of sync with the file system.
- **`~` for the current package** keeps the package name in one place (`tsootr.toml`), so renaming a package touches no source file. The sign `~` is read as "home": the package's own root. Paths are always absolute rather than relative to the current file, so an import line reads the same everywhere and survives moving files.
- **Items are private by default**: forgetting `export` is a compile error with a one-word fix. Forgetting to hide something would raise no error, and once other code uses it, hiding it is a breaking change. Public-by-default (Kotlin) and all-public (C) were considered and rejected for this reason.
- **Members follow their type**: most methods of an exported type are meant for its users, so the word stands on the few that aren't. `helper` is easy to see and easy to search for.
- **The prelude is the weakest scope.** Every name you declare or import hides a prelude name with the same spelling. Making prelude names reserved was considered and rejected: each addition to the prelude would then break every program that already used the name. Libraries can't cause such clashes at all, because there are no glob imports. Rust's prelude works the same way.
- **No glob imports and no cycles** make the dependency graph clear to humans, tools and AI models, and keep incremental builds fast.
- **No install-time scripts** remove the largest supply-chain attack vector in npm/PyPI/crates.
- **MVS + proxy + lock file** give reproducible builds by default.
