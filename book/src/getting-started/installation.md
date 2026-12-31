# Installation & Building

`libregx` is a pure-FOL package with a `build.fol` manifest, an `.make.lua` recipe file for [oslo](https://github.com/termworks/oslo), and a Nix flake (`flake.nix`) for reproducible development environments.

## Prerequisites

- The **`fol`** toolchain (compiler, test runner, formatter).
- Optional: **[oslo](https://github.com/termworks/oslo)** for `oslo make` build recipes.
- Optional: **Nix** (with flakes enabled) to enter the pinned development shell.

### Using the Nix Development Shell

The repository ships a `flake.nix` that pins `nixpkgs`, `flake-utils`, and `fol` (`github:fol-lang/fol`), providing `fol`, `clang`, `mold`, `pkg-config`, and `git-cliff` in `devShells.default`:

```sh
nix develop
```

If you use `direnv`, allow the environment in the repository root to load the flake automatically.

## Package Manifest (`build.fol`)

`build.fol` declares `libregx` (`version = "0.2.0"`, `kind = "lib"`, `license = "MIT"`) with only FOL's internal standard library (`std`) as a dependency. All targets use `fol_model = "memo"`:

| Artifact / Export | Type | Root | Description |
| :--- | :--- | :--- | :--- |
| `root` | Exported module | `src/lib.fol` | Top-level FOL library module |
| `libregx` | Exported static lib | `src/lib.fol` | Compiled static library archive |
| `libregx` | Executable | `src/main.fol` | Standalone CLI binary (installed & runnable) |
| `libregx-test` | Test target | `test/main.fol` | Complete test runner across all 8 suites |

### Consuming `libregx` in a FOL Project

Import the library from a local checkout using `loc`, or via your project's `build.fol` dependency graph:

```fol
use std: pkg = {"std"};
use libregx: loc = {"../libregx/src"};
```

Once imported, all facade functions, procedures, and submodules (`libregx::regex`, `libregx::ast`, `libregx::utf8`, `libregx::cclass`, `libregx::hir`, `libregx::nfa`, `libregx::vm`, `libregx::parse`, `libregx::app`) are available under the `libregx` namespace.

## Building with `oslo make`

Run `oslo make` in the `libregx` root to list available recipes. The primary recipes defined in `.make.lua` are:

| Recipe | Alias | Description |
| :--- | :--- | :--- |
| `oslo make build` | `b` | Build binary with `fol code --profile $PROFILE build` (default `PROFILE=release`) into `.fol/install/bin/libregx` and print size & linkage report |
| `oslo make run` | `r` | Run the CLI via `fol code run -- ...` (pass flag arguments via `--args "..."`) |
| `oslo make test` | `t` | Execute all test suites (`fol code test`) |
| `oslo make check` | `vet` | Typecheck and verify proofs without producing binaries (`fol code check`) |
| `oslo make fmt` | — | Format `build.fol` and all `.fol` files under `src/` and `test/` |
| `oslo make fmt-check` | — | Verify formatting in a temporary copy; fails if any source file needs formatting |
| `oslo make verify` | `v` | Run the full local quality gate: `fmt-check` → `check` → `test` |
| `oslo make clean` | — | Run `fol tool clean` and remove `.fol/` and local binary |
| `oslo make compile` | `c` | Run `clean` followed by `build` |
| `oslo make install` | — | Build and install `.fol/install/bin/libregx` to `$PREFIX/bin/libregx` (default `PREFIX=$HOME/.local`) |
| `oslo make uninstall` | — | Remove `$PREFIX/bin/libregx` |
| `oslo make version` | — | Print the resolved package version (`libregx v0.2.0`) |
| `oslo make changelog` | — | Regenerate `CHANGELOG.md` using `git-cliff` |
| `oslo make release` | — | Tag/cut a release using `git-rel` (`--type patch\|minor\|major\|M.m.p`) |

### Common Workflows

Build a release binary and install it to `~/.local/bin`:

```sh
oslo make build
oslo make install
```

Build with the debug profile:

```sh
PROFILE=debug oslo make build
```

Run the full verification gate before committing:

```sh
oslo make verify
```

Run the CLI directly through `oslo make run`:

```sh
oslo make run explain "(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})"
oslo make run --args "-i" match "hello" README.md
```

## Direct `fol` Commands

If you are not using `oslo`, the underlying `fol` commands are:

```sh
fol code --profile release build
fol code test
fol code check
```
