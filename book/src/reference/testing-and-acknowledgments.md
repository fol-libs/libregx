# Testing & Acknowledgments

## Test Suites

The `libregx-test` target (`test/main.fol`) runs eight dedicated test suites sharing common assertion helpers in `test/helpers.fol`. Run the entire test suite with:

```sh
oslo make test
# or the full formatting + typecheck + test gate:
oslo make verify
```

### Suite Overview

| Suite File | Runner Function | Focus & Coverage |
| :--- | :--- | :--- |
| `test/t_utf8_cclass.fol` | `suite_utf8_cclass` | Multi-byte UTF-8 forward/reverse decoding (`Aé中🦀`), encoding, char-boundary checks, Unicode properties, Kelvin sign / diacritic case folding, `CharClass` algebra (`difference`, `fold_case`, `negate`), Unicode scripts (`Greek`) |
| `test/t_parser.fol` | `suite_parser` | `dump_ast`, `dump_bytecode`, `pattern_of`, hex/Unicode/control escapes, `\Q...\E` (standalone and in classes), inline comments `(?#...)`, set operations (`&&`, `--`, `~~`), brace literal fallback, and 28 compile-error rejection cases (unclosed groups/classes, reversed ranges, invalid hex/surrogates, unknown properties/flags, duplicate/invalid group names, out-of-range backrefs, stacked quantifiers) |
| `test/t_match.fol` | `suite_match` | Literals, `.` vs `(?s).`, bracket classes with leading `]`/`-`, shorthands (`\d`/`\w`/`\s`/`\h` and negations), POSIX classes (`[:xdigit:]`, `[:^digit:]`), greedy/lazy/swap-greed quantifiers, leftmost-first alternation, anchors (`^`, `$`, `\A`, `\z`, `\Z`, `(?m)`, `\b`, `\B`), numbered/named/optional captures, `is_full_match`, `find_at` left-context preservation, zero-width `find_all` |
| `test/t_advanced.fol` | `suite_advanced` | Backreferences (`\1`, `\k<name>`, `\g{N}`, `\g<name>`, `(?P=name)`, case-insensitive, unmatched vs empty), positive/negative lookahead with inner captures, fixed and variable-length lookbehind (including UTF-8 and nested lookarounds), atomic groups `(?>...)`, possessive quantifiers (`++`, `*+`, `?+`, `{m,n}+`), inline/scoped flags (`(?i)`, `(?i:...)`, `(?-i)`, `(?x)`, `(?-u)`), Unicode properties/scripts (`Greek`, `Han`, `Lu`, `Ll`, `\P{ASCII}`), Unicode class set ops, multiline `^$` edge cases, and real-world email / IPv4 / SemVer patterns |
| `test/t_replace_split.fol` | `suite_replace_split` | Template expansion (`$&`, `` $` ``, `$'`, `$$`, `$N`, `${N}`, `${name}`), `replace`, `replace_n`, `replace_all`, zero-width replacement, closure-based `replace_with` and `replace_all_with`, `split` and `split_n`, `escape` round-trip, `RegexSet` (`compile_set`, `set_is_match`, `set_matches`), and one-shot helpers (`test`, `sub`, `sub_all`) |
| `test/t_engines.fol` | `suite_engines` | Engine selection verification (`pike+dfa`, `pike`, `backtrack`), 27-pattern × 11-text cross-engine parity matrix across `pike_is_match`, `pike_search`, `dfa_is_match`, and `bt_search` (anchored & unanchored, `start = 0` & `start = 1`, including span equality), linear-time ReDoS immunity tests (`(a?)^25 a^25`, `(a+)+b`, `(a|aa)+b`, `^([a-zA-Z]+)*$`), and empty-loop safety in both PikeVM and Backtracker |
| `test/t_torture.fol` | `suite_torture` | Edge cases and stress tests: greedy `()*` vs lazy `()*?` empty captures, zero-repeat capture registration `(a){0}b`, lookaround thousands-separator replacement, complex backreference/lookaround interplay, Kelvin sign & long-s folding in literals and classes, Cyrillic/Greek/emoji matching, DFA >512-state fallback to PikeVM, 300-branch alternation, 120-deep nesting & 220-deep rejection, `MAX_INSTS` compile-bomb rejection `(a{100}){1000}`, `(a?)^50 a^50` ReDoS check, zero-width UTF-8 split/replace, NUL bytes, non-UTF-8-boundary `*_at` rejection, lookahead capture rollback on branch failure, 12-group templates, and pathological backtracker step-limit termination |
| `test/t_cli.fol` | `suite_cli` | `app::help_text`, `app::version_text`, `app::run_cli` exit codes (`0`, `1`, `2`) across `--help`, `--version`, `test`, `explain`, `match`, unknown commands, and bad patterns |

---

## Acknowledgments

`libregx` is built on linear-time finite automata techniques and modern regex engine architecture pioneered by the following authors, projects, and standards (from `ACKNOWLEDGMENT.md`):

### Algorithmic & Architectural Foundations

- **Russ Cox** ([swtch.com/~rsc/regexp/](https://swtch.com/~rsc/regexp/)) — for the foundational articles and designs covering linear-time Thompson NFA simulation, PikeVM leftmost-first capture semantics, and on-the-fly Lazy DFA construction immune to catastrophic backtracking (ReDoS).
- **[`rust-lang/regex`](https://github.com/rust-lang/regex)** (MIT / Apache-2.0, Andrew Gallant / BurntSushi & contributors) — inspired the multi-engine architecture (AST → HIR static analysis → literal prefix and 256-bit start-byte prefiltering → PikeVM, Lazy DFA, and bounded backtracker dispatch, `RegexSet`, and ReDoS/Unicode test methodology).

### Standards

- **The Unicode Standard** (Unicode Consortium) — UTS #18 (Unicode Regular Expressions), UAX #24 (Unicode Script Property), UAX #44 (Unicode Character Database general categories), and Simple Case Folding tables.

---

## License

`libregx` is licensed under the **MIT License** (Copyright © 2026 bresilla). See `LICENSE` in the repository root for full license text.
