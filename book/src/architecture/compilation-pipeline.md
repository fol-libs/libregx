# Compilation Pipeline & Prefiltering

When you call `libregx::compile` or `libregx::compile_with`, a pattern string passes through a multi-stage pipeline—from UTF-8 codepoint primitives and character class algebra, through recursive-descent parsing and static HIR analysis, into a flat NFA bytecode `Program` ready for VM execution.

```text
pattern: str + Options
        │
        ▼
  ┌───────────┐    src/utf8/   (UTF-8 decode, Unicode props, simple case folding)
  │   parse   │─── src/cclass/ (128-bit ASCII mask + sorted ranges + predicates)
  └─────┬─────┘    src/parse/  (recursive-descent parser, backref resolution)
        │
        ▼ ast::Ast (arena-allocated nodes + class table + named group map)
  ┌───────────┐
  │    hir    │    src/hir/    (anchoredness, min/max bytes, literal prefix,
  └─────┬─────┘                 256-bit start-byte mask, engine flags)
        │
        ▼ hir::Info
  ┌───────────┐
  │    nfa    │    src/nfa/    (flat Inst bytecode + SubProg queue for
  └─────┬─────┘                 lookarounds, atomics, possessives)
        │
        ▼ nfa::Program (wrapped in regex::Regex)
  ┌───────────┐
  │    vm     │    src/vm/     (prefilter -> Lazy DFA / PikeVM / Backtracker)
  └───────────┘
```

---

## Stage 1: UTF-8 & Unicode Primitives (`src/utf8/`)

`src/utf8/lib.fol` and `src/utf8/props.fol` provide zero-dependency UTF-8 and Unicode support:

- **Forward & reverse stepping:** `decode_at` decodes 1–4 byte UTF-8 sequences (strictly rejecting overlong encodings, invalid continuation bytes, and surrogates by returning `U+FFFD` with `width = 1`). `decode_prev` walks backward up to 3 continuation bytes to decode the preceding scalar, enabling O(1) lookbehind stepping and `\b`/`\B` boundary checks. `is_char_boundary` validates byte offsets before any `*_at` search starts.
- **Unicode properties:** `props.fol` defines 13 property IDs (`PROP_DIGIT` through `PROP_MARK`) dispatched via `match_prop(prop_id, cp)`—where negative IDs encode negated properties—using fast ASCII checks for `cp < 128` and FOL's built-in `.chr_is_alpha`, `.chr_is_digit`, `.chr_is_space`, `.chr_lower`, `.chr_upper` intrinsics plus Unicode mark/punct/hspace tables for non-ASCII scalars.
- **Simple case folding:** `fold_char(cp, unicode)` and `chars_eq_ci(a, b, unicode)` handle ASCII folding and Unicode simple folding, including special pairs Kelvin sign (`U+212A` ↔ `k`) and Latin small letter long s (`U+017F` ↔ `s`).

---

## Stage 2: Character Class Algebra (`src/cclass/`)

Every bracket class, shorthand, POSIX class, and `\p{...}` property lowers into a `cclass::CharClass`:

```fol
typ[exp] CharClass: rec = {
    ascii_lo: int,        // bitmask for U+0000..U+003F (0..63)
    ascii_hi: int,        // bitmask for U+0040..U+007F (64..127)
    ranges: vec[Range],   // sorted, merged non-ASCII [lo, hi] ranges (lo >= 128)
    preds: vec[int],      // dynamic Unicode property IDs (negative = negated)
    neg_non_ascii: bol,   // complement flag when dynamic preds are negated
};
```

- **O(1) ASCII membership:** Testing any ASCII codepoint (`0..127`) is a single bit test against `ascii_lo` or `ascii_hi`.
- **O(log R) non-ASCII ranges:** Non-ASCII ranges are clamped to `[128, 0x10FFFF]`, sorted, and coalesced by `ranges_normalize`, then queried with binary search (`ranges_contain`).
- **Set operations:** `union_of`, `negate`, `intersect`, `difference`, and `symmetric_diff` operate directly on the 128-bit ASCII mask and sorted range vectors. When `negate` is applied to a class without dynamic `preds`, it computes the exact range complement; when `preds` are present, it flips `neg_non_ascii`.
- **Case folding:** `fold_case(cc, unicode)` folds ASCII letters in the bitmask, maps `PROP_UPPER`/`PROP_LOWER` predicates to `PROP_ALPHA`, adds Kelvin/long-s equivalents, and expands non-ASCII ranges (up to width 4096) with their `.chr_lower`/`.chr_upper` counterparts.

---

## Stage 3: Recursive-Descent Parser & Arena AST (`src/ast/`, `src/parse/`)

`parse::parse_with(pattern, flags)` parses the pattern into an arena-allocated `ast::Ast`:

- **Flat arena storage:** Nodes live in `nodes: vec[ast::Node]` indexed by `int` IDs; compiled character classes live in `classes: vec[cclass::CharClass]` referenced by index from `NK_CLASS` nodes.
- **Grammar hierarchy:** `parse_alt` → `parse_concat` → `parse_atom` + `parse_quantifier`.
- **Flag scoping:** `parse_alt` saves `p.flags` on entry and restores it on exit, so standalone inline flags `(?i)` affect only the enclosing group/alternation while `(?i:...)` scopes flags strictly to its body.
- **Feature tracking:** As AST nodes are created, `Ast` records four capability flags: `has_backref`, `has_lookaround`, `has_atomic`, and `has_possessive`.
- **Backreference resolution:** After the entire AST is built, `resolve_backrefs` validates every numeric backreference against `1..capture_count` and resolves every named backreference (`\k<name>`, `\g<name>`, `(?P=name)`) via `named_groups: map[str, int]`.
- **Safety caps:** `MAX_DEPTH = 200` bounds group and character-class nesting; `MAX_REPEAT = 10000` bounds `{m,n}` counts.

---

## Stage 4: Static HIR Analysis & Prefiltering (`src/hir/`)

`hir::analyze(tree)` performs a single static pass over the AST and produces `hir::Info`:

```fol
typ[exp] Info: rec = {
    anchored_start: bol,      // pattern must begin at byte offset 0 (\A or non-multiline ^)
    min_bytes: int,           // minimum byte length any match can have
    max_bytes: int,           // maximum byte length (-1 if unbounded)
    prefix: vec[u8],          // exact case-sensitive leading literal UTF-8 bytes
    has_start_set: bol,       // true if start_b0..start_b3 is a valid non-nullable filter
    start_b0: int,            // 256-bit start-byte mask: bytes 0..63
    start_b1: int,            // bytes 64..127
    start_b2: int,            // bytes 128..191
    start_b3: int,            // bytes 192..255
    needs_backtrack: bol,     // has_backref | has_lookaround | has_atomic | has_possessive
    has_complex_assert: bol,  // contains anchors other than StartText / EndText
};
```

### What Each Analysis Computes

1. **Anchoredness (`is_anchored_start`):** Returns `true` when every path from the root must satisfy `ANCHOR_START_TEXT` (`\A`, or `^` without `(?m)`) before consuming any input—including across alternations where *every* branch is start-anchored (e.g., `^a|^b`).
2. **Length bounds (`node_min_bytes` / `node_max_bytes`):**
   - Used for fast early rejection (`n - start_pos < info.min_bytes` in search, and `n < min_bytes or (max_bytes >= 0 and n > max_bytes)` in `is_full_match`).
   - Also computed per subprogram (`SubProg.min_bytes` / `SubProg.max_bytes`) to bound the backward search window of variable-length lookbehind assertions!
3. **Exact literal prefix (`collect_prefix`):** Extracts leading case-sensitive `NK_CHAR` UTF-8 bytes through concatenations, capture/atomic wrappers, anchors, and bounded repeats (`1 <= min_rep <= 32`), stopping at the first non-literal or case-insensitive node.
4. **256-bit start-byte mask (`compute_start_bytes`):** Builds a four-word bitset (`b0..b3`) covering all valid UTF-8 lead bytes that can begin a match. For `NK_CLASS`, it copies `cc.ascii_lo`/`cc.ascii_hi` directly into `b0`/`b1` and sets UTF-8 lead bytes `194..244` (`0xC2..0xF4`) whenever `can_match_non_ascii` is true. Enabled only when the pattern is non-nullable and every starting construct has a finite lead-byte set (`has_start_set = sb.valid and not sb.nullable`).
5. **Complex assertion check (`has_complex_assert`):** Flags whether the pattern contains any anchor other than `ANCHOR_START_TEXT` or `ANCHOR_END_TEXT` (i.e., `^`/`$` in multiline mode, `\Z`, `\b`, or `\B`). Patterns with complex assertions bypass the Lazy DFA and run on PikeVM.

### Runtime Prefilter (`vm::find_candidate`)

Before running the VM at a starting offset `pos`, `vm::find_candidate(info, bytes, pos)` applies three fast filters in priority order:

1. **Start-anchored patterns:** Immediately rejects if `pos != 0` or if `bytes[0..len(prefix)]` does not match `info.prefix`.
2. **Exact literal prefix (`len(info.prefix) > 0`):** Scans forward with `find_prefix` for the next byte-exact occurrence of `info.prefix`.
3. **Start-byte bitmask (`info.has_start_set`):** Scans forward byte-by-byte until `hir::start_set_has(info, bytes[i])` is true.

All three engines (Lazy DFA, PikeVM, and Backtracker) call `find_candidate` on unanchored searches—and even re-invoke it mid-search whenever the active NFA thread list empties or the Lazy DFA hits `DFA_DEAD`!

---

## Stage 5: Flat NFA Bytecode Lowering (`src/nfa/`)

`nfa::compile(tree)` lowers the AST into a flat `vec[nfa::Inst]` instruction stream wrapped in `SAVE 0` ... `SAVE 1` + `MATCH` (recording group `0`, the overall match span), capped at `MAX_INSTS = 100000`.

### Instruction Set

| Opcode | Code | Operands | Meaning |
| :--- | :--- | :--- | :--- |
| `OP_CHAR` | `0` | `arg1 = cp` | Match exact Unicode scalar `cp` |
| `OP_CHAR_CI` | `1` | `arg1 = cp`, `arg2 = unicode (0/1)` | Match `cp` case-insensitively |
| `OP_ANY` | `2` | — | Match any scalar except `\n` |
| `OP_ANY_ALL` | `3` | — | Match any scalar including `\n` |
| `OP_CLASS` | `4` | `arg1 = class_idx` | Match scalar in `prog.classes[class_idx]` |
| `OP_SPLIT` | `5` | `out1`, `out2` | Non-deterministic branch; `out1` has higher priority than `out2` |
| `OP_JMP` | `6` | `out1` | Unconditional jump to `out1` |
| `OP_SAVE` | `7` | `arg1 = slot` | Record current byte offset into capture slot `slot` (`group*2` start, `group*2+1` end) |
| `OP_ASSERT` | `8` | `arg1 = anchor_kind` | Zero-width assertion evaluated by `vm::eval_assert` |
| `OP_MATCH` | `9` | — | Accept match |
| `OP_BACKREF` | `10` | `arg1 = group_id`, `arg2 = flags (bit0=ci, bit1=u)` | Match previously captured group text |
| `OP_LOOK` | `11` | `arg1 = look_kind`, `arg2 = sub_idx` | Execute lookaround `prog.sub_progs[sub_idx]` |
| `OP_ATOMIC` | `12` | `arg1 = sub_idx` | Execute atomic/possessive `prog.sub_progs[sub_idx]` and commit first match |
| `OP_LOOP_ENTER` | `13` | `arg1 = loop_id` | Backtracker guard: record `pos` on entering unbounded loop body |
| `OP_LOOP_CHECK` | `14` | `arg1 = loop_id` | Backtracker guard: fail iteration if `pos` did not advance since `LOOP_ENTER` |

### Subprogram Lowering

Atomic groups `(?>...)`, possessive quantifiers (`*+`, `++`, `?+`, `{m,n}+`), and lookarounds (`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`) are queued as separate `SubProg` entries and appended after the main program's `OP_MATCH`, each terminated by its own `OP_MATCH`:

- A **possessive quantifier** is lowered to `OP_ATOMIC` pointing to a `SubProg` compiled with `force_greedy = true`.
- **Loop guards** (`OP_LOOP_ENTER` / `OP_LOOP_CHECK`) are emitted on unbounded repetitions **only when `info.needs_backtrack` is true**. For pure finite-automaton patterns (PikeVM / Lazy DFA), visited-generation tracking already prevents epsilon cycles, so unbounded repetitions compile to tighter `OP_SPLIT` loops without loop-guard instructions.
