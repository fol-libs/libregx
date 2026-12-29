# Matching, Captures & RegexSet

All core library routines are re-exported at the top level of `libregx` (`src/lib.fol`) and implemented in `src/regex/lib.fol`.

---

## Core Types

### `regex::Options`

Compilation options passed to `compile_with`. Construct defaults with `libregx::default_options()`.

```fol
typ[exp] Options: rec = {
    case_insensitive: bol,  // default: false  (?i)
    multi_line: bol,        // default: false  (?m)
    dot_all: bol,           // default: false  (?s)
    extended: bol,          // default: false  (?x)
    swap_greed: bol,        // default: false  (?U)
    unicode: bol,           // default: true   (?u)
};
```

### `regex::Regex`

An immutable compiled regular expression holding an `nfa::Program`. Compile once and borrow (`[bor]re`) across searches.

```fol
typ[exp] Regex: rec = {
    prog: nfa::Program,
};
```

### `regex::Match`

Represents a byte-indexed half-open match span `[start, end)` together with the matched UTF-8 slice `text`.

```fol
typ[exp] Match: rec = {
    start: int,
    end: int,
    text: str,
};
```

### `regex::Captures`

Holds the source text and raw capture-slot byte offsets (`slots: vec[int]`, where group `i` spans `[slots[2*i], slots[2*i + 1])`, or `-1` when unmatched). Use the `cap_*` helper functions rather than indexing `slots` directly.

```fol
typ[exp] Captures: rec = {
    text: str,
    slots: vec[int],
};
```

### `regex::RegexSet`

A compiled collection of patterns for simultaneous multi-pattern testing.

```fol
typ[exp] RegexSet: rec = {
    items: vec[Regex],
};
```

---

## Compiling Patterns

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `default_options` | `fun default_options(): regex::Options` | Returns default options (`unicode = true`, all other flags `false`) |
| `compile` | `pro compile(pattern: str): regex::Regex / ast::Error` | Compiles `pattern` with `default_options()` |
| `compile_with` | `pro compile_with(pattern: str, opts: regex::Options): regex::Regex / ast::Error` | Compiles `pattern` with custom `Options` |

```fol
var[mut] opts: libregx::regex::Options = libregx::default_options();
opts.case_insensitive = true;
opts.extended = true;

var re: libregx::regex::Regex = libregx::compile_with(
    "  (?<proto> https? ) ://  (?<host> [^/]+ )  ",
    opts
) || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};
```

---

## Boolean Matching

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `is_match` | `pro is_match(re[bor]: regex::Regex, text: str): bol` | Returns `true` if `re` matches anywhere in `text` (uses Lazy DFA when eligible) |
| `is_match_at` | `pro is_match_at(re[bor]: regex::Regex, text: str, start: int): bol` | Searches starting at byte offset `start` while preserving left context for `\b` and lookbehind; returns `false` if `start` is out of range or not a valid UTF-8 character boundary |
| `is_full_match` | `pro is_full_match(re[bor]: regex::Regex, text: str): bol` | Returns `true` iff `re` matches the **entire** string `text` from byte `0` to `.len(text)` |

### Preserving Left Context with `*_at`

Unlike slicing a string before matching, `is_match_at`, `find_at`, and `captures_at` keep the full input buffer intact so assertions like `\b`, `^`, and `(?<=...)` evaluate accurately against characters before `start`:

```fol
var re: libregx::regex::Regex = libregx::compile("\\bbar\\b") || on(_e) { return 1; };
// Starting at offset 3 ("bar bar"), offset 3 is preceded by 'o' (word char),
// so \b fails at 3 and finds the standalone "bar" at offset 7.
var m: opt[libregx::regex::Match] = libregx::find_at([bor]re, "foobar bar", 3);
```

If `start` falls in the middle of a multi-byte UTF-8 sequence (e.g., offset `1` in `"éa"`), `is_match_at` returns `false` and `find_at` / `captures_at` return `nil`.

### `is_full_match` Semantics

`is_full_match` checks whether the pattern matches the entire input from byte `0` to `len` without needing to wrap the pattern in `^(?:...)$`. Note that unlike `find`, `is_full_match("a|ab", "ab")` returns `true` because the full-input check requires reaching `OP_MATCH` at the end of the string.

---

## Finding Match Spans

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `find` | `pro find(re[bor]: regex::Regex, text: str): opt[regex::Match]` | Returns the leftmost-first match span in `text`, or `nil` |
| `find_at` | `pro find_at(re[bor]: regex::Regex, text: str, start: int): opt[regex::Match]` | Leftmost-first match starting at or after byte offset `start` |
| `find_all` | `pro find_all(re[bor]: regex::Regex, text: str): vec[regex::Match]` | Returns all non-overlapping leftmost-first matches in `text` |

When `find_all` encounters a zero-width match (`m.start == m.end`, such as with `a*` or `\b`), it records the empty match and advances by one UTF-8 scalar (`utf8::next_pos`) before searching again, terminating cleanly after checking the end of the string.

```fol
var re: libregx::regex::Regex = libregx::compile("\\d+") || on(_e) { return 1; };
var matches: vec[libregx::regex::Match] = libregx::find_all([bor]re, "ports: 80, 443, 8080");
var[mut] i: int = 0;
while (i < .len(matches)) {
    std::io::echo_str(
        matches[i].text + " at " + std::fmt::int_to_str(matches[i].start)
        + ".." + std::fmt::int_to_str(matches[i].end)
    );
    i = i + 1;
};
```

---

## Capture Extraction

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `captures` | `pro captures(re[bor]: regex::Regex, text: str): opt[regex::Captures]` | Leftmost-first match with all numbered and named capture slots |
| `captures_at` | `pro captures_at(re[bor]: regex::Regex, text: str, start: int): opt[regex::Captures]` | Same as `captures`, starting at byte offset `start` |
| `captures_all` | `pro captures_all(re[bor]: regex::Regex, text: str): vec[regex::Captures]` | All non-overlapping matches with full capture groups |
| `cap_len` | `fun cap_len(caps[bor]: regex::Captures): int` | Total capture slot pairs (`capture_count(re) + 1`, including group `0`) |
| `cap_get` | `fun cap_get(caps[bor]: regex::Captures, index: int): opt[regex::Match]` | Returns `Match` for group `index` (`0` = whole match), or `nil` if unmatched / out of bounds |
| `cap_name` | `fun cap_name(re[bor]: regex::Regex, caps[bor]: regex::Captures, name: str): opt[regex::Match]` | Returns `Match` for named group `name`, or `nil` if unknown or unmatched |
| `cap_text` | `fun cap_text(caps[bor]: regex::Captures, index: int): str` | Convenience wrapper returning the group's matched text, or `""` if unmatched |
| `cap_name_text` | `fun cap_name_text(re[bor]: regex::Regex, caps[bor]: regex::Captures, name: str): str` | Convenience wrapper returning a named group's text, or `""` if unknown/unmatched |

### Handling Optional Capture Groups

Because `cap_text` and `cap_name_text` return `""` for both an unmatched optional group and a group that matched an empty string, use `cap_get` or `cap_name` whenever you need to distinguish `nil` (unmatched) from `""` (matched zero bytes):

```fol
var re: libregx::regex::Regex = libregx::compile("(a)|(b)") || on(_e) { return 1; };
var caps: opt[libregx::regex::Captures] = libregx::captures([bor]re, "b");
when(caps) {
    on(c) {
        when(libregx::cap_get([bor]c, 1)) {
            on(m) { std::io::echo_str("group 1: " + m.text); }
            * { std::io::echo_str("group 1 did not participate"); }
        };
        std::io::echo_str("group 2: " + libregx::cap_text([bor]c, 2)); // "b"
    }
    * { }
};
```

---

## Multi-Pattern Matching (`RegexSet`)

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `compile_set` | `pro compile_set(patterns[bor]: vec[str]): regex::RegexSet / ast::Error` | Compiles every pattern in `patterns` (with default options); reports the first `ast::Error` if any fails |
| `set_is_match` | `pro set_is_match(set[bor]: regex::RegexSet, text: str): bol` | Returns `true` as soon as any pattern in `set` matches `text` |
| `set_matches` | `pro set_matches(set[bor]: regex::RegexSet, text: str): vec[int]` | Returns the 0-based indices (in ascending order) of all patterns in `set` that match `text` |

```fol
var rules: vec[str] = { "^ERR:", "^WARN:", "\\btimeout\\b", "status=5\\d\\d" };
var set: libregx::regex::RegexSet = libregx::compile_set([bor]rules) || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};

var line: str = "ERR: upstream timeout status=504";
var hits: vec[int] = libregx::set_matches([bor]set, line);
// hits == { 0, 2, 3 }
```

---

## One-Shot Matching Helpers

When compiling a pattern once for a single check:

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `test` | `pro test(pattern: str, text: str): bol / ast::Error` | Compiles `pattern` and returns `is_match` |
| `match_first` | `pro match_first(pattern: str, text: str): opt[regex::Match] / ast::Error` | Compiles `pattern` and returns `find` |
