# Pattern Syntax

`libregx` supports modern regular expression syntax covering UTF-8 literals, rich escape sequences, bracket character classes with set algebra, POSIX and Unicode properties/scripts, greedy/lazy/possessive quantifiers, inline/scoped flags, anchors, variable-length lookarounds, atomic groups, and numbered/named backreferences.

Patterns are always decoded as UTF-8 scalars. The **Unicode flag (`u`) is enabled by default**.

---

## Literals & Escapes

Any non-metacharacter matches its exact UTF-8 codepoint. The regex metacharacters are:

```text
\  .  +  *  ?  (  )  |  [  ]  {  }  ^  $
```

In extended mode (`(?x)`), `#` and unescaped ASCII whitespace are also significant. Use `libregx::escape` to escape all metacharacters (including `#` and `-`) for literal matching.

### Dot Wildcard

| Syntax | Meaning |
| :--- | :--- |
| `.` | Any Unicode scalar **except** `\n` (`U+000A`) |
| `(?s).` | Any Unicode scalar **including** `\n` (`dot_all` mode) |

### Character & Control Escapes

| Escape | Codepoint | Description |
| :--- | :--- | :--- |
| `\a` | `U+0007` | Bell (BEL) |
| `\f` | `U+000C` | Form feed (FF) |
| `\n` | `U+000A` | Line feed (LF) |
| `\r` | `U+000D` | Carriage return (CR) |
| `\t` | `U+0009` | Horizontal tab (HT) |
| `\v` | `U+000B` | Vertical tab (VT) |
| `\0` | `U+0000` | NUL byte |
| `\b` *(inside `[...]` only)* | `U+0008` | Backspace (outside `[...]`, `\b` is a word boundary) |
| `\cA`–`\cZ`, `\ca`–`\cz` | `ch & 0x1F` | ASCII control character (e.g., `\cA` = `U+0001`) |
| `\xHH` | 2 hex digits | Byte/codepoint `U+0000`–`U+00FF` |
| `\x{H...}` | 1–6 hex digits | Unicode scalar up to `U+10FFFF` |
| `\uHHHH` | 4 hex digits | BMP Unicode scalar |
| `\u{H...}` | 1–6 hex digits | Unicode scalar up to `U+10FFFF` (e.g. `\u{1F980}` = `🦀`) |
| `\UHHHHHHHH` | 8 hex digits | Unicode scalar up to `U+10FFFF` |
| `\Q...\E` | Literal quote | Treats all characters until `\E` (or end of pattern) as literals; works inside `[...]` as well |
| `\<char>` | Escaped literal | Any non-special escaped UTF-8 character matches itself literally |

Hex and Unicode escapes reject surrogate codepoints (`U+D800`–`U+DFFF`) and values above `U+10FFFF` at compile time.

---

## Shorthand Classes

Shorthand escapes work both standalone and inside `[...]`. Their behavior depends on the `u` (Unicode) flag:

| Escape | Unicode (`u`, default) | ASCII-only (`(?-u)`) |
| :--- | :--- | :--- |
| `\d` | Unicode decimal digits (`PROP_DIGIT`) | `[0-9]` |
| `\D` | Negation of `\d` | `[^0-9]` |
| `\w` | Unicode alphanumerics, combining marks, and connector punctuation (`PROP_WORD`) | `[0-9A-Za-z_]` |
| `\W` | Negation of `\w` | `[^0-9A-Za-z_]` |
| `\s` | Unicode whitespace (`PROP_SPACE`) | `[ \t\n\r\v\f]` |
| `\S` | Negation of `\s` | `[^ \t\n\r\v\f]` |
| `\h` | Horizontal whitespace (` `, `\t`, `U+00A0`, `U+1680`, `U+2000`–`U+200A`, `U+202F`, `U+205F`, `U+3000`) | `[ \t]` |
| `\H` | Negation of `\h` | `[^ \t]` |

---

## Bracket Character Classes & Set Operations

Character classes match a single Unicode scalar from a set of codepoints:

| Syntax | Meaning |
| :--- | :--- |
| `[abc]` | Matches `a`, `b`, or `c` |
| `[^abc]` | Matches any Unicode scalar except `a`, `b`, or `c` |
| `[a-z0-9_]` | Inclusive ranges and literals |
| `[]a]`, `[^]a]` | Leading `]` immediately after `[` or `[^` is a literal `]` |
| `[-a]`, `[a-]` | Leading or trailing `-` is a literal `-` |
| `[\Qa-z\E]` | Literal characters `a`, `-`, `z` (range `-` is quoted) |
| `[a-z&&[^aeiou]]` | **Intersection** (`&&`): elements in both LHS and nested RHS `[...]` |
| `[a-z--[aeiou]]` | **Difference** (`--`): elements in LHS not in nested RHS `[...]` |
| `[a-f~~[d-i]]` | **Symmetric difference** (`~~`): elements in either LHS or RHS, but not both |

Empty character classes (`[]` and `[^]`) and reversed ranges (`[z-a]`) are compile-time errors. Set operators (`&&`, `--`, `~~`) require a nested `[...]` on their right-hand side.

### POSIX Character Classes

Inside `[...]`, `libregx` recognizes standard ASCII POSIX classes and their negated `[:^name:]` forms:

| POSIX Class | Equivalent ASCII Set |
| :--- | :--- |
| `[:alnum:]` | `[0-9A-Za-z]` |
| `[:alpha:]` | `[A-Za-z]` |
| `[:ascii:]` | `[\x00-\x7F]` |
| `[:blank:]` | `[ \t]` |
| `[:cntrl:]` | `[\x00-\x1F\x7F]` |
| `[:digit:]` | `[0-9]` |
| `[:graph:]` | `[\x21-\x7E]` |
| `[:lower:]` | `[a-z]` |
| `[:print:]` | `[\x20-\x7E]` |
| `[:punct:]` | `[!-/:-@[-`{-~]` |
| `[:space:]` | `[ \t\n\r\v\f]` |
| `[:upper:]` | `[A-Z]` |
| `[:word:]` | `[0-9A-Za-z_]` |
| `[:xdigit:]` | `[0-9A-Fa-f]` |

Example: `^[[:xdigit:]]+$` matches hexadecimal strings; `^[[:^digit:]]+$` matches non-ASCII-digit characters.

### Unicode Properties & Scripts

Use `\p{Name}` (positive) or `\P{Name}` (negated), or the single-letter shorthand `\pL` / `\PL`, both standalone and inside `[...]`. Property names are normalized by lowercasing and ignoring `_`, `-`, and spaces (for example, `Uppercase_Letter`, `uppercase-letter`, and `Lu` are identical).

**General Categories & Properties:**

| Accepted Names (case/separator-insensitive) | Internal Predicate |
| :--- | :--- |
| `L`, `Letter`, `Alphabetic` | `utf8::PROP_ALPHA` |
| `Lu`, `Uppercase_Letter`, `Upper`, `Uppercase` | `utf8::PROP_UPPER` |
| `Ll`, `Lowercase_Letter`, `Lower`, `Lowercase` | `utf8::PROP_LOWER` |
| `N`, `Nd`, `Number`, `Decimal_Number`, `Digit` | `utf8::PROP_DIGIT` |
| `Z`, `Zs`, `Space`, `White_Space` | `utf8::PROP_SPACE` |
| `P`, `Punctuation`, `Punct` | `utf8::PROP_PUNCT` |
| `C`, `Cc`, `Control`, `Cntrl` | `utf8::PROP_CNTRL` |
| `M`, `Mn`, `Mark` | `utf8::PROP_MARK` |
| `Alnum` | `utf8::PROP_ALNUM` |
| `Word` | `utf8::PROP_WORD` |
| `Graph` | `utf8::PROP_GRAPH` |
| `Print` | `utf8::PROP_PRINT` |

**Scripts & Range Classes:**

| Name | Codepoint Coverage |
| :--- | :--- |
| `ASCII` | `U+0000`–`U+007F` |
| `Hex_Digit`, `ASCII_Hex_Digit` | `0-9`, `A-F`, `a-f` |
| `Latin` | Basic Latin, Latin-1 Supplement, Latin Extended-A/B/Additional |
| `Greek` | Greek and Coptic (`U+0370`–`U+03FF`), Greek Extended (`U+1F00`–`U+1FFF`) |
| `Cyrillic` | Cyrillic (`U+0400`–`U+04FF`), Cyrillic Supplement (`U+0500`–`U+052F`) |
| `Arabic` | Arabic (`U+0600`–`U+06FF`), Arabic Supplement (`U+0750`–`U+077F`) |
| `Hebrew` | Hebrew (`U+0590`–`U+05FF`) |
| `Devanagari` | Devanagari (`U+0900`–`U+097F`) |
| `Thai` | Thai (`U+0E00`–`U+0E7F`) |
| `Hiragana` | Hiragana (`U+3040`–`U+309F`) |
| `Katakana` | Katakana (`U+30A0`–`U+30FF`) |
| `Han` | CJK Unified Ideographs (`U+4E00`–`U+9FFF`) & Extension A (`U+3400`–`U+4DBF`) |
| `Hangul` | Hangul Jamo, Compatibility Jamo, and Hangul Syllables (`U+AC00`–`U+D7A3`) |

---

## Quantifiers

| Greedy | Lazy | Possessive | Meaning |
| :--- | :--- | :--- | :--- |
| `e*` | `e*?` | `e*+` | 0 or more |
| `e+` | `e+?` | `e++` | 1 or more |
| `e?` | `e??` | `e?+` | 0 or 1 |
| `e{m}` | `e{m}?` | `e{m}+` | Exactly `m` times |
| `e{m,}` | `e{m,}?` | `e{m,}+` | At least `m` times |
| `e{m,n}` | `e{m,n}?` | `e{m,n}+` | Between `m` and `n` times (inclusive) |
| `e{,n}` | `e{,n}?` | `e{,n}+` | Between `0` and `n` times (inclusive) |

**Behavior notes:**
- **Swap greed (`(?U)`):** Inverts default greedy/lazy behavior—`e+` becomes lazy and `e+?` becomes greedy. Possessive quantifiers (`e++`) remain possessive.
- **Possessive quantifiers** (`*+`, `++`, `?+`, `{m,n}+`) commit their greedily matched repetitions and never backtrack into them; using one automatically triggers the bounded backtracker engine.
- **Malformed braces:** A `{` that does not form a valid quantifier (for example, `a{foo}`) is treated as a literal `{` rather than a syntax error.
- **Limits:** `m` and `n` must satisfy `m <= n` and `<= 10000` (`MAX_REPEAT`). Stacked quantifiers like `a**` or `a+*`, or leading quantifiers like `*abc`, are compile errors.

---

## Alternation, Groups & Inline Flags

### Alternation

`a|b|c` uses **leftmost-first** (Perl/PCRE/Rust-regex) semantics: at the earliest starting position in the text, earlier branches take precedence over later branches even if a later branch would yield a longer match. For example, `a|ab` matches `"a"` on `"ab"`, whereas `ab|a` matches `"ab"`. Empty branches (`a|`, `|a`, `(a||b)`) are permitted.

### Grouping Forms

| Syntax | Description |
| :--- | :--- |
| `(e)` | Numbered capturing group (1-indexed; group `0` is the whole match) |
| `(?<name>e)` | Named capturing group (also accessible by its numeric index) |
| `(?P<name>e)` | Python/RE2-style named capturing group |
| `(?:e)` | Non-capturing group |
| `(?>e)` | **Atomic group**: commits the first match of `e` and discards inner choice points (dispatches to backtracker) |
| `(?#...)` | Inline comment group (ignored; `\)` escapes a closing paren inside the comment) |
| `(?flags)` | Inline flag toggle for the remainder of the current group/alternation |
| `(?flags:e)` | Scoped flag group (flags restored after `)`) |

Group names must start with an ASCII letter or `_` and continue with ASCII word characters (`[A-Za-z_][A-Za-z0-9_]*`). Duplicate group names are rejected at compile time. Maximum group/class nesting depth is `200` (`MAX_DEPTH`).

### Flags

Flags can be enabled (`(?im)`) or disabled after a hyphen (`(?-i)`, `(?i-ms)`):

| Flag | `Options` Field | Default | Effect |
| :--- | :--- | :--- | :--- |
| `i` | `case_insensitive` | `false` | Case-insensitive matching with simple Unicode case folding (including Kelvin sign `U+212A` ↔ `k`/`K` and long-s `U+017F` ↔ `s`/`S`) |
| `m` | `multi_line` | `false` | `^` and `$` match start/end of lines around `\n` in addition to text boundaries |
| `s` | `dot_all` | `false` | `.` matches `\n` as well as all other Unicode scalars |
| `x` | `extended` | `false` | Ignores unescaped ASCII whitespace and `# ... \n` comments outside `[...]` |
| `U` | `swap_greed` | `false` | Swaps greedy (`*`, `+`, `?`, `{m,n}`) and lazy (`*?`, `+?`, `??`, `{m,n}?`) |
| `u` | `unicode` | `true` | Enables Unicode semantics for `\d`, `\w`, `\s`, `\h`, `\b`, `\B`, and case folding |

---

## Anchors & Zero-Width Assertions

| Syntax | Mode | Matches When |
| :--- | :--- | :--- |
| `^` | default (`(?-m)`) | Start of text (`pos == 0`) |
| `^` | `(?m)` | `pos == 0`, or immediately after `\n` before at least one more byte (`pos < len and bytes[pos - 1] == '\n'`) |
| `$` | default (`(?-m)`) | End of text (`pos == len`) |
| `$` | `(?m)` | End of text (`pos == len`) or immediately before `\n` (`bytes[pos] == '\n'`) |
| `\A` | always | Start of text (`pos == 0`) |
| `\z` | always | End of text (`pos == len`) |
| `\Z` | always | End of text (`pos == len`) or immediately before a final trailing `\n` (`pos == len - 1 and bytes[len - 1] == '\n'`) |
| `\b` | `(?u)` / `(?-u)` | Word boundary: exactly one side is a word character (Unicode word if `u`, ASCII `[0-9A-Za-z_]` if `-u`) |
| `\B` | `(?u)` / `(?-u)` | Non-word boundary: both sides are word characters or both are non-word characters |

---

## Lookarounds

Lookarounds are zero-width assertions that inspect surrounding text without consuming it. Any lookaround triggers the bounded backtracker engine (`engine_name == "backtrack"`).

| Syntax | Kind | Description |
| :--- | :--- | :--- |
| `(?=e)` | Positive lookahead | Succeeds if `e` matches starting at the current position |
| `(?!e)` | Negative lookahead | Succeeds if `e` does **not** match starting at the current position |
| `(?<=e)` | Positive lookbehind | Succeeds if `e` matches ending at the current position |
| `(?<!e)` | Negative lookbehind | Succeeds if `e` does **not** match ending at the current position |

**Highlights:**
- **Variable-length lookbehind is supported:** Patterns such as `(?<=a+b)c`, `(?<!foo|foobar)baz`, `(?<=é+)x`, and nested lookbehinds like `(?<=a(?<=ba))c` work seamlessly. HIR computes `min_bytes` and `max_bytes` for the lookbehind subprogram to narrow the scan window, stepping only on valid UTF-8 character boundaries.
- **Captures inside positive lookarounds:** Capturing groups inside `(?=...)` and `(?<=...)` are preserved on match and rolled back if an enclosing branch later fails.

---

## Backreferences

Backreferences match the exact text previously captured by a group. Using a backreference automatically selects the bounded backtracker engine.

| Syntax | Description |
| :--- | :--- |
| `\1`–`\9` | Backreference to numbered capture group 1–9 |
| `\g{N}`, `\g<N>` | Backreference to arbitrary numbered group `N` (supports multi-digit indices) |
| `\g{name}`, `\g<name>` | Backreference to named group `name` |
| `\k<name>` | Named backreference (Perl/.NET/Oniguruma style) |
| `(?P=name)` | Named backreference (Python style) |

**Semantics:**
- **Validation:** Numeric indices must be in `1..capture_count` and named references must name an existing capture group; invalid references fail at compile time.
- **Case sensitivity:** Backreferences honor the `i` and `u` flags active where the backreference appears (e.g., `(?i)(\w+)\s+\1` matches `"Hello hElLo"`).
- **Unparticipating groups:** Referencing a group that never matched fails (`(a)?b\1` does not match `"b"`), while a group that matched an empty string succeeds (`(a?)b\1` matches `"b"`).
