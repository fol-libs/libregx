# API Index

This reference catalogs every exported constant, record type, function (`fun[exp]`), and procedure (`pro[exp]`) across all modules of `libregx`.

---

## `libregx` (Top-Level Facade — `src/lib.fol`)

### Constants

- `VERSION: str` — `"0.2.0"`

### Compilation & Errors

- `fun default_options(): regex::Options`
- `fun format_error(err[bor]: ast::Error): str`
- `pro compile(pattern: str): regex::Regex / ast::Error`
- `pro compile_with(pattern: str, opts: regex::Options): regex::Regex / ast::Error`

### Matching & Captures

- `pro is_match(re[bor]: regex::Regex, text: str): bol`
- `pro is_match_at(re[bor]: regex::Regex, text: str, start: int): bol`
- `pro is_full_match(re[bor]: regex::Regex, text: str): bol`
- `pro find(re[bor]: regex::Regex, text: str): opt[regex::Match]`
- `pro find_at(re[bor]: regex::Regex, text: str, start: int): opt[regex::Match]`
- `pro find_all(re[bor]: regex::Regex, text: str): vec[regex::Match]`
- `pro captures(re[bor]: regex::Regex, text: str): opt[regex::Captures]`
- `pro captures_at(re[bor]: regex::Regex, text: str, start: int): opt[regex::Captures]`
- `pro captures_all(re[bor]: regex::Regex, text: str): vec[regex::Captures]`
- `fun cap_len(caps[bor]: regex::Captures): int`
- `fun cap_get(caps[bor]: regex::Captures, index: int): opt[regex::Match]`
- `fun cap_name(re[bor]: regex::Regex, caps[bor]: regex::Captures, name: str): opt[regex::Match]`
- `fun cap_text(caps[bor]: regex::Captures, index: int): str`
- `fun cap_name_text(re[bor]: regex::Regex, caps[bor]: regex::Captures, name: str): str`

### Replacement, Splitting & Escaping

- `pro replace(re[bor]: regex::Regex, text: str, repl: str): str`
- `pro replace_all(re[bor]: regex::Regex, text: str, repl: str): str`
- `pro replace_n(re[bor]: regex::Regex, text: str, repl: str, limit: int): str`
- `pro replace_with(re[bor]: regex::Regex, text: str, f: {fun (caps: regex::Captures): str}): str`
- `pro replace_all_with(re[bor]: regex::Regex, text: str, f: {fun (caps: regex::Captures): str}): str`
- `pro split(re[bor]: regex::Regex, text: str): vec[str]`
- `pro split_n(re[bor]: regex::Regex, text: str, limit: int): vec[str]`
- `fun escape(literal: str): str`

### `RegexSet` & One-Shot Helpers

- `pro compile_set(patterns[bor]: vec[str]): regex::RegexSet / ast::Error`
- `pro set_is_match(set[bor]: regex::RegexSet, text: str): bol`
- `pro set_matches(set[bor]: regex::RegexSet, text: str): vec[int]`
- `pro test(pattern: str, text: str): bol / ast::Error`
- `pro match_first(pattern: str, text: str): opt[regex::Match] / ast::Error`
- `pro sub(pattern: str, text: str, repl: str): str / ast::Error`
- `pro sub_all(pattern: str, text: str, repl: str): str / ast::Error`

### Introspection

- `fun pattern_of(re[bor]: regex::Regex): str`
- `fun capture_count(re[bor]: regex::Regex): int`
- `fun capture_names(re[bor]: regex::Regex): vec[str]`
- `fun engine_name(re[bor]: regex::Regex): str`
- `pro dump_ast(pattern: str): str / ast::Error`
- `pro dump_bytecode(re[bor]: regex::Regex): str`

---

## `libregx::regex` (`src/regex/lib.fol`, `src/regex/replace.fol`)

### Types

- `Options`: `{ case_insensitive: bol, multi_line: bol, dot_all: bol, extended: bol, swap_greed: bol, unicode: bol }`
- `Match`: `{ start: int, end: int, text: str }`
- `Captures`: `{ text: str, slots: vec[int] }`
- `Regex`: `{ prog: nfa::Program }`
- `RegexSet`: `{ items: vec[Regex] }`

### Additional Exported Routines

In addition to backing every routine re-exported by `src/lib.fol`, `libregx::regex` exports:

- `pro expand_template(re[bor]: Regex, src[bor]: vec[u8], slots[bor]: vec[int], repl[bor]: vec[u8], out[mut, bor]: vec[u8]): non`

---

## `libregx::utf8` (`src/utf8/lib.fol`, `src/utf8/props.fol`)

### Types & Constants

- `Utf8Char`: `{ cp: int, width: int }`
- Property IDs: `PROP_DIGIT` (`1`), `PROP_WORD` (`2`), `PROP_SPACE` (`3`), `PROP_HSPACE` (`4`), `PROP_ALPHA` (`5`), `PROP_UPPER` (`6`), `PROP_LOWER` (`7`), `PROP_ALNUM` (`8`), `PROP_PUNCT` (`9`), `PROP_CNTRL` (`10`), `PROP_GRAPH` (`11`), `PROP_PRINT` (`12`), `PROP_MARK` (`13`)

### UTF-8 Codec & Byte Slicing

- `fun to_u8(n: int): u8`
- `fun byte_at(bytes[bor]: vec[u8], pos: int): int`
- `fun is_valid_scalar(cp: int): bol`
- `fun is_char_boundary(bytes[bor]: vec[u8], pos: int): bol`
- `fun decode_at(bytes[bor]: vec[u8], pos: int): Utf8Char`
- `fun decode_prev(bytes[bor]: vec[u8], pos: int): Utf8Char`
- `fun next_pos(bytes[bor]: vec[u8], pos: int): int`
- `fun prev_pos(bytes[bor]: vec[u8], pos: int): int`
- `pro push_cp(out[mut, bor]: vec[u8], cp: int): non`
- `fun encode_cp(cp: int): str`
- `fun slice_bytes(bytes[bor]: vec[u8], start: int, end_ex: int): vec[u8]`
- `fun slice_str(bytes[bor]: vec[u8], start: int, end_ex: int): str`
- `pro push_slice(out[mut, bor]: vec[u8], src[bor]: vec[u8], start: int, end_ex: int): non`
- `pro push_str(out[mut, bor]: vec[u8], text: str): non`
- `fun hex_val(b: int): int`

### Character Properties & Case Folding

- ASCII predicates: `is_ascii_digit`, `is_ascii_upper`, `is_ascii_lower`, `is_ascii_alpha`, `is_ascii_alnum`, `is_ascii_word`, `is_ascii_space`, `is_ascii_blank`, `is_ascii_xdigit`, `is_ascii_cntrl`, `is_ascii_graph`, `is_ascii_print`, `is_ascii_punct` (all `fun (cp: int): bol`)
- Unicode predicates: `is_unicode_mark`, `is_unicode_digit`, `is_unicode_alpha`, `is_unicode_upper`, `is_unicode_lower`, `is_unicode_alnum`, `is_unicode_word`, `is_unicode_space`, `is_unicode_hspace`, `is_unicode_cntrl`, `is_unicode_punct`, `is_unicode_graph`, `is_unicode_print` (all `fun (cp: int): bol`)
- `fun is_word_char(cp: int, unicode: bol): bol`
- `fun fold_char(cp: int, unicode: bol): int`
- `fun chars_eq_ci(a: int, b: int, unicode: bol): bol`
- `fun match_prop(prop_id: int, cp: int): bol`

---

## `libregx::cclass` (`src/cclass/lib.fol`, `src/cclass/presets.fol`)

### Types & Constants

- `MAX_CP: int` — `1114111` (`0x10FFFF`)
- `Range`: `{ lo: int, hi: int }`
- `CharClass`: `{ ascii_lo: int, ascii_hi: int, ranges: vec[Range], preds: vec[int], neg_non_ascii: bol }`

### Class Construction & Set Algebra

- `fun empty(): CharClass`
- `fun any_char(): CharClass`
- `pro add_range(cc[mut, bor]: CharClass, lo_in: int, hi_in: int): non`
- `pro add_char(cc[mut, bor]: CharClass, cp: int): non`
- `pro add_pred(cc[mut, bor]: CharClass, pred_id: int): non`
- `pro from_range(lo: int, hi: int): CharClass`
- `pro union_of(a[bor]: CharClass, b[bor]: CharClass): CharClass`
- `fun negate(cc[bor]: CharClass): CharClass`
- `fun intersect(a[bor]: CharClass, b[bor]: CharClass): CharClass`
- `fun difference(a[bor]: CharClass, b[bor]: CharClass): CharClass`
- `pro symmetric_diff(a[bor]: CharClass, b[bor]: CharClass): CharClass`
- `pro fold_case(cc[bor]: CharClass, unicode: bol): CharClass`
- `fun contains(cc[bor]: CharClass, cp: int): bol`
- `fun can_match_non_ascii(cc[bor]: CharClass): bol`

### Presets

- `pro digits(unicode: bol): CharClass`
- `pro word(unicode: bol): CharClass`
- `pro space(unicode: bol): CharClass`
- `pro hspace(unicode: bol): CharClass`
- `pro shorthand(ch: int, unicode: bol): opt[CharClass]`
- `pro posix_class(name: str): opt[CharClass]`
- `pro unicode_property(name: str, negated: bol): opt[CharClass]`

---

## `libregx::ast` (`src/ast/lib.fol`, `src/ast/dump.fol`)

### Constants

- Node kinds: `NK_EMPTY` (`0`), `NK_CHAR` (`1`), `NK_ANY` (`2`), `NK_CLASS` (`3`), `NK_ANCHOR` (`4`), `NK_CONCAT` (`5`), `NK_ALT` (`6`), `NK_REPEAT` (`7`), `NK_CAPTURE` (`8`), `NK_ATOMIC` (`9`), `NK_LOOK` (`10`), `NK_BACKREF` (`11`)
- Anchor kinds: `ANCHOR_START_TEXT` (`0`), `ANCHOR_END_TEXT` (`1`), `ANCHOR_END_TEXT_NL` (`2`), `ANCHOR_START_LINE` (`3`), `ANCHOR_END_LINE` (`4`), `ANCHOR_WORD` (`5`), `ANCHOR_NON_WORD` (`6`), `ANCHOR_ASCII_WORD` (`7`), `ANCHOR_ASCII_NON_WORD` (`8`)
- Repeat modes: `REP_GREEDY` (`0`), `REP_LAZY` (`1`), `REP_POSSESSIVE` (`2`)
- Lookaround kinds: `LOOK_POS_AHEAD` (`0`), `LOOK_NEG_AHEAD` (`1`), `LOOK_POS_BEHIND` (`2`), `LOOK_NEG_BEHIND` (`3`)

### Types

- `Error`: `{ message: str, offset: int, pattern: str }`
- `Flags`: `{ case_insensitive: bol, multi_line: bol, dot_all: bol, extended: bol, swap_greed: bol, unicode: bol }`
- `Node`: `{ kind: int, val: int, child: int, children: vec[int], min_rep: int, max_rep: int, mode: int, name: str, flag_i: bol, flag_u: bol }`
- `Ast`: `{ pattern: str, root: int, nodes: vec[Node], classes: vec[cclass::CharClass], capture_count: int, named_groups: map[str, int], group_names: vec[str], has_backref: bol, has_lookaround: bol, has_atomic: bol, has_possessive: bol }`

### Builders & Utilities

- `fun default_flags(): Flags`
- `fun make_error(msg: str, offset: int, pattern: str): Error`
- `fun format_error(err[bor]: Error): str`
- `fun new_ast(pattern: str): Ast`
- `pro add_node(a[mut, bor]: Ast, node: Node): int`
- `pro node_empty(a[mut, bor]: Ast): int`
- `pro node_char(a[mut, bor]: Ast, cp: int, ci: bol, unicode: bol): int`
- `pro node_any(a[mut, bor]: Ast, dot_all: bol): int`
- `pro node_class(a[mut, bor]: Ast, cc: cclass::CharClass): int`
- `pro node_anchor(a[mut, bor]: Ast, kind: int): int`
- `pro node_concat(a[mut, bor]: Ast, items: vec[int]): int`
- `pro node_alt(a[mut, bor]: Ast, branches: vec[int]): int`
- `pro node_repeat(a[mut, bor]: Ast, child: int, min_rep: int, max_rep: int, mode: int): int`
- `pro node_capture(a[mut, bor]: Ast, child: int, group_idx: int, name: str): int`
- `pro node_atomic(a[mut, bor]: Ast, child: int): int`
- `pro node_look(a[mut, bor]: Ast, child: int, look_kind: int): int`
- `pro node_backref(a[mut, bor]: Ast, group_idx: int, name: str, ci: bol, unicode: bol): int`
- `pro dump(a[bor]: Ast): str`

---

## `libregx::parse` (`src/parse/lib.fol`)

- `pro parse(pattern: str): ast::Ast / ast::Error`
- `pro parse_with(pattern: str, flags: ast::Flags): ast::Ast / ast::Error`

---

## `libregx::hir` (`src/hir/lib.fol`)

### Types

- `ByteSet`: `{ valid: bol, nullable: bol, b0: int, b1: int, b2: int, b3: int }`
- `Info`: `{ anchored_start: bol, min_bytes: int, max_bytes: int, prefix: vec[u8], has_start_set: bol, start_b0: int, start_b1: int, start_b2: int, start_b3: int, needs_backtrack: bol, has_complex_assert: bol }`

### Routines

- `fun start_set_has(info[bor]: Info, b: int): bol`
- `fun node_min_bytes(tree[bor]: ast::Ast, id: int): int`
- `fun node_max_bytes(tree[bor]: ast::Ast, id: int): int`
- `pro analyze(tree[bor]: ast::Ast): Info`

---

## `libregx::nfa` (`src/nfa/lib.fol`, `src/nfa/compile.fol`)

### Constants

- Opcodes: `OP_CHAR` (`0`), `OP_CHAR_CI` (`1`), `OP_ANY` (`2`), `OP_ANY_ALL` (`3`), `OP_CLASS` (`4`), `OP_SPLIT` (`5`), `OP_JMP` (`6`), `OP_SAVE` (`7`), `OP_ASSERT` (`8`), `OP_MATCH` (`9`), `OP_BACKREF` (`10`), `OP_LOOK` (`11`), `OP_ATOMIC` (`12`), `OP_LOOP_ENTER` (`13`), `OP_LOOP_CHECK` (`14`)
- `MAX_INSTS: int` — `100000`

### Types

- `Inst`: `{ op: int, arg1: int, arg2: int, out1: int, out2: int }`
- `SubProg`: `{ start_pc: int, min_bytes: int, max_bytes: int }`
- `Program`: `{ pattern: str, insts: vec[Inst], classes: vec[cclass::CharClass], sub_progs: vec[SubProg], capture_count: int, named_groups: map[str, int], group_names: vec[str], loop_count: int, info: hir::Info }`

### Routines

- `pro compile(tree[bor]: ast::Ast): Program / ast::Error`
- `pro dump(prog[bor]: Program): str`

---

## `libregx::vm` (`src/vm/lib.fol`, `pike.fol`, `dfa.fol`, `backtrack.fol`)

### Types

- `MatchResult`: `{ matched: bol, slots: vec[int] }`

### Shared Utilities & Dispatch

- `fun no_match(): MatchResult`
- `fun eval_assert(kind: int, bytes[bor]: vec[u8], pos: int): bol`
- `fun match_char_inst(prog[bor]: nfa::Program, ins[bor]: nfa::Inst, cp: int): bol`
- `fun find_candidate(info[bor]: hir::Info, bytes[bor]: vec[u8], start: int): int`
- `fun make_slots(count: int): vec[int]`
- `pro is_match(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start: int, anchored: bol): bol`
- `pro search(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start: int, anchored: bol, want_captures: bol): MatchResult`
- `pro full_match(prog[bor]: nfa::Program, bytes[bor]: vec[u8]): bol`

### Direct Engine Entry Points

- `pro pike_search(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start_pos: int, anchored: bol, want_captures: bol): MatchResult`
- `pro pike_is_match(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start_pos: int, anchored: bol): bol`
- `pro pike_full_match(prog[bor]: nfa::Program, bytes[bor]: vec[u8]): bol`
- `pro dfa_is_match(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start_pos: int, anchored: bol): int`
- `pro bt_search(prog[bor]: nfa::Program, bytes[bor]: vec[u8], start_pos: int, anchored: bol): MatchResult`

---

## `libregx::app` (`src/app/lib.fol`)

- `con VERSION: str` — `"0.2.0"`
- `fun version_text(): str`
- `fun help_text(): str`
- `pro run_cli(args[bor]: vec[str]): int`
