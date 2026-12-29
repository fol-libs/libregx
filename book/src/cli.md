# CLI Reference

`libregx` ships a standalone command-line binary built from `src/main.fol` and `src/app/lib.fol`. It exposes five subcommands (`match`, `replace`, `split`, `test`, `explain`) plus `--help` and `--version`.

## Synopsis

```sh
libregx match   [OPTIONS] PATTERN [FILE...]
libregx replace [OPTIONS] PATTERN REPL [FILE]
libregx split   [OPTIONS] PATTERN [FILE]
libregx test    [OPTIONS] PATTERN TEXT
libregx explain [OPTIONS] PATTERN
libregx -h | --help | help
libregx -V | --version
```

## Exit Codes

| Exit Code | Constant | Meaning |
| :---: | :--- | :--- |
| `0` | `EXIT_OK` | Success (or at least one match found for `match` / `test`) |
| `1` | `EXIT_NOMATCH` | No match found (`match` and `test` only) |
| `2` | `EXIT_ERROR` | Usage error, unknown command/option, regex compile error, or file I/O / UTF-8 error |

All error messages are written to `stderr` prefixed with `libregx: `.

---

## Common Pattern Flags

These four flags are accepted by all five subcommands (`match`, `replace`, `split`, `test`, `explain`):

| Short | Long | `Options` Field | Description |
| :--- | :--- | :--- | :--- |
| `-i` | `--ignore-case` | `case_insensitive = true` | Case-insensitive matching |
| `-m` | `--multiline` | `multi_line = true` | `^` and `$` match line boundaries |
| `-s` | `--dotall` | `dot_all = true` | `.` matches newlines (`\n`) |
| `-x` | `--extended` | `extended = true` | Ignore unescaped whitespace and `#` comments |

Use `--` to stop option parsing when a pattern starts with a hyphen (for example, `libregx test -- -foo x-fooy`). In `replace`, `split`, `test`, and `explain`, option parsing also stops automatically once the first positional argument (`PATTERN`) is seen, so `REPL` or `TEXT` arguments starting with `-` do not require `--`.

---

## Subcommands

### `match` — Filter Matching Lines

```sh
libregx match [OPTIONS] PATTERN [FILE...]
```

Searches each input line-by-line (splitting on `\n`, trimming a single trailing empty element when the input ends with `\n`). Reads `stdin` when no `FILE` is provided or when `FILE` is `-`. When multiple files are passed, output lines are prefixed with `FILE:`.

**Subcommand-specific options:**

| Short | Long | Description |
| :--- | :--- | :--- |
| `-v` | `--invert` | Select non-matching lines instead of matching lines |
| `-n` | `--line-number` | Prefix each output line with its 1-based line number (`N:`) |
| `-c` | `--count` | Print only the count of selected lines per input |
| `-o` | `--only-matching` | Print each matched substring on its own line (ignored when `-v` is set) |
| `-q` | `--quiet` | Suppress all stdout output and exit `0` immediately upon the first hit |

**Examples:**

```sh
# Print matching lines with line numbers across multiple files
libregx match -i -n 'error|warn' app.log worker.log

# Extract every IPv4-like token from stdin
libregx match -o '\b\d{1,3}(?:\.\d{1,3}){3}\b' < access.log

# Count non-comment lines
libregx match -v -c '^\s*(#|$)' config.ini

# Silent check for shell conditionals
if libregx match -q '^READY$' status.txt; then
    echo "Service ready"
fi
```

---

### `replace` — Substitute Matches

```sh
libregx replace [OPTIONS] PATTERN REPL [FILE]
```

Applies template replacement (`$0..$N`, `$name`, `${N}`, `${name}`, `$&`, `` $` ``, `$'`, `$$`) across the entire input from `FILE` (or `stdin` if omitted or `-`) and writes the result to `stdout`.

**Subcommand-specific options:**

| Flag | Description |
| :--- | :--- |
| `--first` | Replace only the first match (`regex::replace`) instead of all matches (`regex::replace_all`) |

**Examples:**

```sh
# Reformat ISO dates from YYYY-MM-DD to DD/MM/YYYY
printf '2026-12-26\n' | libregx replace '(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})' '${d}/${m}/${y}'
# Output: 26/12/2026

# Replace only the first occurrence in a file
libregx replace --first 'version = "[^"]+"' 'version = "0.2.0"' config.toml
```

---

### `split` — Split Input by Pattern

```sh
libregx split [OPTIONS] PATTERN [FILE]
```

Splits the input from `FILE` (or `stdin` if omitted or `-`) by `PATTERN` and prints each resulting piece on its own line.

**Subcommand-specific options:**

| Flag | Description |
| :--- | :--- |
| `--limit N` | Maximum number of output pieces (non-negative integer; `0` means unlimited) |

**Examples:**

```sh
printf 'a, b,  c,d' | libregx split ',\s*'
# Output:
# a
# b
# c
# d

printf 'key=val=extra' | libregx split --limit 2 '='
# Output:
# key
# val=extra
```

---

### `test` — Inspect Matches & Capture Groups

```sh
libregx test [OPTIONS] PATTERN TEXT
```

Runs `regex::captures_all` on the literal `TEXT` argument and prints every match and every capture group with byte offsets (`[start..end]`) and escaped display strings (`\n`, `\r`, `\t`, `\\`, `\"`). Unmatched optional groups print `<unmatched>`. If no match is found, prints `no match` and exits with code `1`.

**Example:**

```sh
libregx test '(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})' 'date: 2026-12-26'
```

Output:

```text
match 0 [6..16]: "2026-12-26"
  group 1 (y) [6..10]: "2026"
  group 2 (m) [11..13]: "12"
  group 3 (d) [14..16]: "26"
```

---

### `explain` — Dump Metadata, AST & NFA Bytecode

```sh
libregx explain [OPTIONS] PATTERN
```

Compiles `PATTERN` and prints its HIR metadata (`pattern`, `engine`, `captures`, `min_len`, `anchored`), the parsed AST tree (`ast::dump`), and the disassembled NFA bytecode (`nfa::dump`).

**Example (linear-time `pike+dfa` pattern):**

```sh
libregx explain '(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})'
```

Output:

```text
pattern:  (?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})
engine:   pike+dfa
captures: 3
min_len:  10
anchored: false

AST:
Concat
  Capture(#1 'y')
    Repeat(4..4, greedy)
      Class(#0)
  Char('-')
  Capture(#2 'm')
    Repeat(2..2, greedy)
      Class(#1)
  Char('-')
  Capture(#3 'd')
    Repeat(2..2, greedy)
      Class(#2)

Bytecode:
0000: SAVE 0
0001: SAVE 2
0002: CLASS #0
0003: CLASS #0
0004: CLASS #0
0005: CLASS #0
0006: SAVE 3
0007: CHAR U+2d
0008: SAVE 4
0009: CLASS #1
0010: CLASS #1
0011: SAVE 5
0012: CHAR U+2d
0013: SAVE 6
0014: CLASS #2
0015: CLASS #2
0016: SAVE 7
0017: SAVE 1
0018: MATCH
```

**Example (extended-syntax `backtrack` pattern with lookbehind subprogram):**

```sh
libregx explain '(?<=a+)b'
```

Output:

```text
pattern:  (?<=a+)b
engine:   backtrack
captures: 0
min_len:  1
anchored: false

AST:
Concat
  LookBehind(+)
    Repeat(1..inf, greedy)
      Char('a')
  Char('b')

Bytecode:
0000: SAVE 0
0001: LOOK kind=2 sub=0
0002: CHAR U+62
0003: SAVE 1
0004: MATCH
0005: CHAR U+61
0006: SPLIT 7, 11
0007: LOOP_ENTER #0
0008: CHAR U+61
0009: LOOP_CHECK #0
0010: JMP 6
0011: MATCH
```

---

## Input File Validation

When reading a file path (anything other than `-`), `app::read_input` checks:

1. Path is not a directory (`<path>: is a directory`).
2. File exists (`<path>: no such file`).
3. File contents are valid UTF-8 (`<path>: is not valid UTF-8`).

Any failure prints an error to `stderr` and exits with status `2`.
