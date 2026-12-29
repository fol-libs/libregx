# Replace, Split, Escape & Inspection

This chapter covers string transformation (`replace*`, `split*`, `escape`, one-shot substitution helpers) and compiled pattern introspection (`pattern_of`, `capture_count`, `capture_names`, `engine_name`, `dump_ast`, `dump_bytecode`, `format_error`).

---

## Template Replacement

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `replace` | `pro replace(re[bor]: regex::Regex, text: str, repl: str): str` | Replaces the **first** match using template `repl` (`replace_n(..., 1)`) |
| `replace_all` | `pro replace_all(re[bor]: regex::Regex, text: str, repl: str): str` | Replaces **all** non-overlapping matches (`replace_n(..., 0)`) |
| `replace_n` | `pro replace_n(re[bor]: regex::Regex, text: str, repl: str, limit: int): str` | Replaces up to `limit` matches (`limit <= 0` means unlimited) |
| `sub` | `pro sub(pattern: str, text: str, repl: str): str / ast::Error` | One-shot compile + `replace` |
| `sub_all` | `pro sub_all(pattern: str, text: str, repl: str): str / ast::Error` | One-shot compile + `replace_all` |

### Replacement Template Syntax

`regex::expand_template` expands the following `$` directives inside `repl`:

| Directive | Expansion |
| :--- | :--- |
| `$$` | Literal `$` character |
| `$&` | Entire match (group `0`) |
| `` $` `` | Substring of `text` **before** the current match (`0..match.start`) |
| `$'` | Substring of `text` **after** the current match (`match.end..len(text)`) |
| `$0`, `$1`, ..., `$N` | Numbered capture group (greedy longest decimal index `<= capture_count`) |
| `${N}` | Braced numbered capture group (disambiguates trailing digits, e.g. `${1}00`) |
| `$name` | Named capture group (`[A-Za-z_][A-Za-z0-9_]*`) |
| `${name}` | Braced named capture group (disambiguates trailing word chars) |

**Edge cases:**
- Unmatched or unknown group references expand to the empty string `""`.
- Multi-digit `$N` resolves the longest prefix `<= capture_count`. For example, with 12 capture groups, `$12` expands group 12; with 3 capture groups, `$12` expands group 1 followed by literal `2`. Use `${1}2` when you always want group 1 followed by `2`.
- A trailing `$`, an unterminated `${`, or `$` followed by an unrecognized punctuation character is emitted literally.
- Zero-width matches (such as lookaround insertions `(?<=\d)(?=(\d{3})+(?!\d))` for thousands separators) advance by one UTF-8 scalar after each replacement.

```fol
// Insert thousands separators using lookbehind + lookahead
var re_sep: libregx::regex::Regex = libregx::compile("(?<=\\d)(?=(\\d{3})+(?!\\d))") || on(_e) {
    return 1;
};
var formatted: str = libregx::replace_all([bor]re_sep, "1234567890", ",");
// formatted == "1,234,567,890"
```

---

## Closure-Based Replacement

When static templates are not enough, pass a transformation function that receives each match's `regex::Captures` and returns the replacement string:

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `replace_with` | `pro replace_with(re[bor]: regex::Regex, text: str, f: {fun (caps: regex::Captures): str}): str` | Replaces the **first** match using `f(caps)` |
| `replace_all_with` | `pro replace_all_with(re[bor]: regex::Regex, text: str, f: {fun (caps: regex::Captures): str}): str` | Replaces **all** non-overlapping matches using `f(caps)` |

```fol
var re_num: libregx::regex::Regex = libregx::compile("\\d+") || on(_e) { return 1; };
var res: str = libregx::replace_all_with(
    [bor]re_num,
    "items: 3, 12, 50",
    fun (c: libregx::regex::Captures): str = {
        var n: int = std::strn::to_int(libregx::cap_text([bor]c, 0), 0);
        return std::fmt::int_to_str(n * 2);
    }
);
// res == "items: 6, 24, 100"
```

---

## Splitting Strings

| Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `split` | `pro split(re[bor]: regex::Regex, text: str): vec[str]` | Splits `text` at every non-overlapping match of `re` (`split_n(..., 0)`) |
| `split_n` | `pro split_n(re[bor]: regex::Regex, text: str, limit: int): vec[str]` | Returns at most `limit` pieces (`limit <= 0` means unlimited; `limit == 1` returns `{ text }`) |

- Leading and trailing delimiters produce empty-string elements: `split(",", ",a,,b,")` yields `{ "", "a", "", "b", "" }`.
- When `re` does not match, `split` returns a single-element vector `{ text }`.
- Zero-width delimiters advance by one UTF-8 scalar: `split("", "aé中")` yields `{ "", "a", "é", "中", "" }`.

```fol
var re_ws: libregx::regex::Regex = libregx::compile("\\s+") || on(_e) { return 1; };
var two_parts: vec[str] = libregx::split_n([bor]re_ws, "one two three four", 2);
// two_parts == { "one", "two three four" }
```

---

## Escaping Literals

```fol
fun[exp] escape(literal: str): str
```

Prefixes a backslash `\` before every regex metacharacter in `literal`:

```text
\  .  +  *  ?  (  )  |  [  ]  {  }  ^  $  #  -
```

Including `#` and `-` makes escaped strings safe both inside extended-mode (`(?x)`) patterns and inside character classes.

```fol
var raw: str = "a+b*c?(d)[e]{1,2}^$|\\.#-";
var pat: str = "^" + libregx::escape(raw) + "$";
var ok: bol = libregx::test(pat, raw) || false; // true
```

---

## Introspection, Disassembly & Error Formatting

`libregx` exposes complete compile-time metadata and human-readable AST/bytecode dumpers:

| Routine | Signature | Description |
| :--- | :--- | :--- |
| `pattern_of` | `fun pattern_of(re[bor]: regex::Regex): str` | Original pattern string used to compile `re` |
| `capture_count` | `fun capture_count(re[bor]: regex::Regex): int` | Number of explicit capturing groups (excluding group `0`) |
| `capture_names` | `fun capture_names(re[bor]: regex::Regex): vec[str]` | Group-name vector indexed by group ID (`index 0` is `""`; unnamed groups are `""`) |
| `engine_name` | `fun engine_name(re[bor]: regex::Regex): str` | Selected engine profile: `"pike+dfa"`, `"pike"`, or `"backtrack"` |
| `dump_ast` | `pro dump_ast(pattern: str): str / ast::Error` | Parses `pattern` (with default flags) and renders an indented AST tree |
| `dump_bytecode` | `pro dump_bytecode(re[bor]: regex::Regex): str` | Disassembles `re.prog.insts` into human-readable NFA bytecode |
| `format_error` | `fun format_error(err[bor]: ast::Error): str` | Formats an error as `"regex error at offset <N>: <message>"` |

### Error Record (`ast::Error`)

```fol
typ[exp] Error: rec = {
    message: str,
    offset: int,
    pattern: str,
};
```

You can either pass `[bor]err` to `libregx::format_error` or inspect `err.offset`, `err.message`, and `err.pattern` directly to build custom caret diagnostics.

### Example: Inspecting a Pattern Programmatically

```fol
var tree_str: str = libregx::dump_ast("^(?P<key>[a-z]+)=(\\d+)$") || "";
std::io::write(tree_str);

var re: libregx::regex::Regex = libregx::compile("a+b") || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};
std::io::echo_str("engine: " + libregx::engine_name([bor]re)); // "pike+dfa"
std::io::write(libregx::dump_bytecode([bor]re));
```
