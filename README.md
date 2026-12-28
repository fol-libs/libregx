# libregx

A full regular expression engine and command-line tool written in pure [FOL](https://github.com/fol-lang/fol), with zero external bindings beyond the bundled `std`.

## Features

- **Linear-time core engines:** Thompson/Pike VM with leftmost-first capture semantics and an on-the-fly Lazy DFA for fast ASCII matching, immune to catastrophic backtracking (ReDoS).
- **Bounded backtracker for extended syntax:** automatic dispatch to an explicit-stack backtracker with undo logging and empty-loop protection when patterns use backreferences, lookarounds, atomic groups, or possessive quantifiers.
- **Prefiltering:** static HIR analysis extracts exact literal prefixes, 256-bit start-byte masks, anchor flags, and length bounds.
- **Full modern regex syntax:**
  - Literals, `.`, control/hex/Unicode escapes (`\xHH`, `\x{...}`, `\uHHHH`, `\u{...}`, `\UHHHHHHHH`, `\cA`), `\Q...\E`
  - Character classes `[...]` / `[^...]`, ranges, shorthands (`\d \D \w \W \s \S \h \H`), POSIX classes (`[:xdigit:]`, `[:^digit:]`), Unicode properties & scripts (`\p{Greek}`, `\p{Han}`, `\p{Lu}`, `\P{ASCII}`), and set operations (`&&`, `--`, `~~`)
  - Greedy, lazy, and possessive quantifiers (`*`, `+`, `?`, `{m}`, `{m,}`, `{m,n}`, `{,n}` with `?` and `+`)
  - Numbered and named captures (`(...)`, `(?P<name>...)`, `(?<name>...)`), non-capturing `(?:...)`, atomic `(?>...)`, comments `(?#...)`, inline/scoped flags `(?imsxUu-imsxUu)` and `(?i:...)`
  - Anchors (`^`, `$`, `\A`, `\z`, `\Z`, `\b`, `\B`) and lookarounds (`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`, including variable-length lookbehind)
  - Backreferences (`\1`..`\9`, `\g{N}`, `\g<name>`, `\k<name>`, `(?P=name)`)
- **Rich library API:** `compile`, `compile_with`, `is_match`, `is_full_match`, `find`, `find_all`, `captures`, `captures_all`, `replace`, `replace_all`, `replace_n`, closure-based `replace_with` / `replace_all_with`, `split`, `split_n`, `escape`, `RegexSet`, and AST/bytecode inspection.

## Library Usage

```fol
use std: pkg = {"std"};
use libregx: loc = {"../libregx/src"};

pro[] main(): int = {
    var re: libregx::regex::Regex = libregx::compile("(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})") || on(e) {
        std::io::write_err(libregx::format_error([bor]e) + "\n");
        return 1;
    };
    var cap: opt[libregx::regex::Captures] = libregx::captures([bor]re, "date: 2026-12-26");
    when(cap) {
        on(c) {
            std::io::echo_str(libregx::cap_name_text([bor]re, [bor]c, "y"));
        }
        * { }
    };
    var swapped: str = libregx::replace_all([bor]re, "2026-12-26", "${d}/${m}/${y}");
    std::io::echo_str(swapped);
    return 0;
};
```

## CLI Usage

```sh
libregx match [-i|-m|-s|-v|-n|-c|-o|-q] PATTERN [FILE...]
libregx replace [-i|-m|-s|--first] PATTERN REPL [FILE]
libregx split [-i|-m|-s|--limit N] PATTERN [FILE]
libregx test [-i|-m|-s|-x] PATTERN TEXT
libregx explain [-i|-m|-s|-x] PATTERN
```

## Project Layout

| Module | Role |
| :--- | :--- |
| `src/utf8/` | UTF-8 decoding/encoding, stepping, Unicode properties, and simple case folding |
| `src/cclass/` | Codepoint `CharClass` (128-bit ASCII bitmask + sorted ranges + predicates) and presets |
| `src/ast/` | Arena-allocated AST, flags, errors, and tree dumper |
| `src/parse/` | Recursive-descent regex parser (groups, flags, escapes, bracket classes) |
| `src/hir/` | Static analysis: anchoredness, length bounds, literal prefix, start-byte mask |
| `src/nfa/` | Flat NFA bytecode compiler and disassembler |
| `src/vm/` | Assertions, prefilter, linear-time PikeVM, Lazy DFA, and bounded backtracker |
| `src/regex/` | High-level `Regex`, `RegexSet`, replacement templates, closure replace, split, escape |
| `src/lib.fol` | Top-level library facade |
| `src/app/` | `libregx` CLI implementation |
| `test/` | Unit, parity, ReDoS, Unicode, replacement, and CLI test suites |

## Building & Testing

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make build       # release binary -> .fol/install/bin/libregx
oslo make test        # run the test suites
oslo make check       # typecheck and verify proofs
oslo make verify      # fmt-check + check + test
oslo make install     # install into $PREFIX/bin
```

## License

MIT. See [LICENSE](LICENSE).
