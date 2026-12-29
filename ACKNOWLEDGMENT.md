# Acknowledgments

`libregx` is a pure-FOL regular expression engine built on linear-time finite
automata techniques and modern regex engine architecture pioneered by the
following authors and projects.

## Algorithmic & Architectural Foundations

- **Russ Cox** (https://swtch.com/~rsc/regexp/) — for the foundational articles
  and designs covering linear-time Thompson NFA simulation, PikeVM leftmost-first
  capture semantics, and on-the-fly Lazy DFA construction immune to catastrophic
  backtracking (ReDoS).
- **[`rust-lang/regex`](https://github.com/rust-lang/regex)** (MIT / Apache-2.0,
  Andrew Gallant / BurntSushi & contributors) — inspired the multi-engine
  architecture (AST → HIR static analysis → literal prefix and 256-bit start-byte
  prefiltering → PikeVM, Lazy DFA, and bounded backtracker dispatch, `RegexSet`,
  and ReDoS/Unicode test methodology).

## Standards

- **The Unicode Standard** (Unicode Consortium) — UTS #18 (Unicode Regular
  Expressions), UAX #24 (Unicode Script Property), UAX #44 (Unicode Character
  Database general categories), and Simple Case Folding tables.
