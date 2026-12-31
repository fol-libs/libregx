# Introduction

`libregx` is a full regular expression engine and command-line utility written in pure [FOL](https://github.com/fol-lang/fol). It depends solely on FOL's bundled `std` package—requiring no C bindings, no external regex runtimes, and no third-party dependencies.

## Design Goals

### Linear-Time Core & ReDoS Immunity

Regular expressions without extended constructs execute on a Thompson/Pike NFA virtual machine (`src/vm/pike.fol`) paired with an on-the-fly Lazy DFA fast path (`src/vm/dfa.fol`). Because both engines track sets of NFA states rather than backtracking through exponential search trees, pathological patterns such as `(a+)+b`, `(a|aa)+b`, `^([a-zA-Z]+)*$`, and `(a?)^n a^n` execute in time linear in input length and are immune to Regular Expression Denial of Service (ReDoS).

### Automatic Backtracker Dispatch for Extended Syntax

When a pattern uses features that exceed finite automata—backreferences (`\1`, `\k<name>`, `\g{N}`, `(?P=name)`), positive or negative lookahead and variable-length lookbehind (`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`), atomic groups (`(?>...)`), or possessive quantifiers (`*+`, `++`, `?+`, `{m,n}+`)—static HIR analysis (`src/hir/lib.fol`) sets `needs_backtrack = true`. At runtime, `vm` automatically dispatches execution to an explicit-stack bounded backtracker (`src/vm/backtrack.fol`) equipped with:

- **Undo-log capture rollback** so failed branches restore capture slots and loop-guard state cleanly.
- **Empty-loop protection** via `OP_LOOP_ENTER` / `OP_LOOP_CHECK` bytecode guards so nullable repetitions such as `(a*)*` never spin indefinitely.
- **Hard resource bounds** (`BT_MAX_STEPS = 2000000` steps and `BT_MAX_DEPTH = 64` subprogram recursion depth) so even adversarial backtracker patterns terminate cleanly.

### Static Analysis & Prefiltering

Before any bytecode executes, `hir::analyze` inspects the parsed AST to derive:

- Exact case-sensitive **literal prefixes** (`prefix: vec[u8]`)
- **256-bit start-byte masks** (`start_b0..start_b3`)
- Start-of-text **anchoredness** (`anchored_start: bol`)
- Match **byte-length bounds** (`min_bytes` and `max_bytes`)

Unanchored searches scan forward with `vm::find_candidate` to skip non-matching spans before invoking the automata or backtracker.

### Zero External Dependencies

`libregx` builds using FOL's `memo` memory model and ships:

- A **static library** (`libregx`) and **exportable FOL module** (`root`, rooted at `src/lib.fol`).
- A standalone **`libregx` CLI binary** (`src/main.fol` → `src/app/lib.fol`) providing `match`, `replace`, `split`, `test`, and `explain`.

## Module Map

| Module | Directory / File | Responsibility |
| :--- | :--- | :--- |
| Facade | `src/lib.fol` | Top-level public API (`VERSION`, compile, match, replace, split, inspect) |
| UTF-8 & Unicode | `src/utf8/` | UTF-8 decode/encode, char-boundary checks, Unicode categories, simple case folding |
| Character Classes | `src/cclass/` | `CharClass` (128-bit ASCII bitmask + sorted ranges + Unicode predicates), set algebra, presets |
| AST | `src/ast/` | Arena-allocated AST nodes (`Ast`, `Node`), `Flags`, `Error` formatting, tree dumper |
| Parser | `src/parse/` | Recursive-descent parser for alternations, quantifiers, escapes, groups, flags, bracket classes |
| HIR Analysis | `src/hir/` | Anchoredness, min/max byte bounds, literal prefix, 256-bit start-byte mask, engine flags |
| NFA Compiler | `src/nfa/` | Flat bytecode `Program`, `Inst`, `SubProg`, lowering & disassembler |
| VM Engines | `src/vm/` | Assertions, prefilter scanning, PikeVM, Lazy DFA, bounded backtracker, dispatch |
| High-Level Regex | `src/regex/` | `Regex`, `Options`, `Match`, `Captures`, `RegexSet`, template & closure replace, split, escape |
| CLI App | `src/app/` | `libregx` command-line frontend (`match`, `replace`, `split`, `test`, `explain`) |

## Version & License

- **Current Version:** `0.2.0` (`libregx::VERSION`)
- **License:** MIT
