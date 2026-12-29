# Quickstart

This guide walks through the core `libregx` workflows in FOL: compiling patterns, handling parse/compile errors, extracting numbered and named captures, replacing text with templates or closures, splitting strings, and matching against a `RegexSet`.

## Compiling Patterns & Error Handling

Pattern compilation returns `regex::Regex / ast::Error`. Use FOL's `|| on(e) { ... }` handler to catch and format syntax or resource-limit errors with `libregx::format_error`:

```fol
use std: pkg = {"std"};
use libregx: loc = {"../libregx/src"};

pro[] main(): int = {
    var re: libregx::regex::Regex = libregx::compile("(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})") || on(e) {
        std::io::write_err(libregx::format_error([bor]e) + "\n");
        return 1;
    };

    if (libregx::is_match([bor]re, "release: 2026-12-26")) {
        std::io::echo_str("matched!");
    };
    return 0;
};
```

To customize compilation flags (`case_insensitive`, `multi_line`, `dot_all`, `extended`, `swap_greed`, `unicode`), start from `libregx::default_options()` and pass the record to `libregx::compile_with`:

```fol
var[mut] opts: libregx::regex::Options = libregx::default_options();
opts.case_insensitive = true;
opts.multi_line = true;

var re: libregx::regex::Regex = libregx::compile_with("^error:.*$", opts) || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};
```

> **Note:** `Regex` values are borrowed (`[bor]re`) on every match, replace, or split call, so you can compile once and reuse the same pattern across any number of inputs.

## Finding Matches & Captures

Use `find` / `find_all` when you only need match spans (`start`, `end`, `text`), and `captures` / `captures_all` when you need sub-group extractions:

```fol
var re: libregx::regex::Regex = libregx::compile("(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})") || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};

var cap: opt[libregx::regex::Captures] = libregx::captures([bor]re, "date: 2026-12-26");
when(cap) {
    on(c) {
        var whole: str = libregx::cap_text([bor]c, 0);              // "2026-12-26"
        var year: str = libregx::cap_name_text([bor]re, [bor]c, "y"); // "2026"
        var month: str = libregx::cap_name_text([bor]re, [bor]c, "m"); // "12"
        var day: str = libregx::cap_text([bor]c, 3);                // "26"
        std::io::echo_str(whole + " -> " + day + "/" + month + "/" + year);
    }
    * {
        std::io::echo_str("no match");
    }
};
```

For optional groups that may not participate in a match, use `libregx::cap_get` or `libregx::cap_name`, which return `opt[libregx::regex::Match]` (`nil` when unmatched).

## Replacing Text

### Template Replacement

`replace`, `replace_all`, and `replace_n` expand `$&` (whole match), `` $` `` (prefix before match), `$'` (suffix after match), `$$` (literal `$`), `$0..$N`, `$name`, `${N}`, and `${name}`:

```fol
var re: libregx::regex::Regex = libregx::compile("(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})") || on(_e) {
    return 1;
};
var swapped: str = libregx::replace_all([bor]re, "2026-12-26", "${d}/${m}/${y}");
// swapped == "26/12/2026"
```

### Closure Replacement

For computed replacements, pass a closure `{fun (caps: libregx::regex::Captures): str}` to `replace_with` (first match) or `replace_all_with` (all matches):

```fol
var re_num: libregx::regex::Regex = libregx::compile("\\d+") || on(_e) { return 1; };
var doubled: str = libregx::replace_all_with(
    [bor]re_num,
    "a3b12c",
    fun (c: libregx::regex::Captures): str = {
        var n: int = std::strn::to_int(libregx::cap_text([bor]c, 0), 0);
        return std::fmt::int_to_str(n * 2);
    }
);
// doubled == "a6b24c"
```

## Splitting & Escaping

Split strings by any regex delimiter using `split` or `split_n`:

```fol
var re_sep: libregx::regex::Regex = libregx::compile(",\\s*") || on(_e) { return 1; };
var fields: vec[str] = libregx::split([bor]re_sep, "a, b,  c,d");
// fields == { "a", "b", "c", "d" }

var head_tail: vec[str] = libregx::split_n([bor]re_sep, "a, b, c, d", 2);
// head_tail == { "a", "b, c, d" }
```

To embed arbitrary user text literally inside a pattern, escape regex metacharacters with `libregx::escape`:

```fol
var literal: str = libregx::escape("price: $9.99 (USD)");
var re: libregx::regex::Regex = libregx::compile("^" + literal + "$") || on(_e) { return 1; };
```

## Matching Multiple Patterns with `RegexSet`

When you want to test a string against a collection of patterns and retrieve the indices of every matching pattern, compile a `RegexSet`:

```fol
var pats: vec[str] = { "^err:", "\\d{3}", "foo|bar", "^ok$" };
var set: libregx::regex::RegexSet = libregx::compile_set([bor]pats) || on(e) {
    std::io::write_err(libregx::format_error([bor]e) + "\n");
    return 1;
};

if (libregx::set_is_match([bor]set, "err: code 404 bar")) {
    var hits: vec[int] = libregx::set_matches([bor]set, "err: code 404 bar");
    // hits == { 0, 1, 2 }
};
```

## One-Shot Convenience Helpers

For quick scripts where you do not need to reuse a compiled `Regex`, `libregx` exposes four one-shot procedures that compile and execute in a single call:

- `libregx::test(pattern, text): bol / ast::Error`
- `libregx::match_first(pattern, text): opt[regex::Match] / ast::Error`
- `libregx::sub(pattern, text, repl): str / ast::Error`
- `libregx::sub_all(pattern, text, repl): str / ast::Error`

```fol
var has_digits: bol = libregx::test("\\d+", "x99y") || false;
var masked: str = libregx::sub_all("\\d+", "1 2 3", "Z") || "";
```
