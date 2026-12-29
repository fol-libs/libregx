# Matching Engines

`libregx` includes three complementary execution engines under `src/vm/`—an on-the-fly **Lazy DFA**, a linear-time **Thompson/Pike VM**, and an explicit-stack **Bounded Backtracker**—plus a lightweight dispatcher that chooses the fastest sound engine automatically.

---

## Engine Selection & Dispatch

Engine capability is decided statically during HIR analysis (`hir::analyze`) and exposed via `libregx::engine_name([bor]re)`:

| `engine_name(re)` | Condition | `is_match` Path | `find` / `captures` Path | `is_full_match` Path |
| :--- | :--- | :--- | :--- | :--- |
| `"pike+dfa"` | `not needs_backtrack` and `not has_complex_assert` | **Lazy DFA** → transparent fallback to **PikeVM** | **PikeVM** | **PikeVM** (`pike_full_match`) |
| `"pike"` | `not needs_backtrack` and `has_complex_assert` (`(?m)^`/`$`, `\Z`, `\b`, `\B`) | **PikeVM** (`pike_is_match`) | **PikeVM** (`pike_search`) | **PikeVM** (`pike_full_match`) |
| `"backtrack"` | `needs_backtrack` (backref, lookaround, atomic group, or possessive quantifier) | **Backtracker** (`bt_search`) | **Backtracker** (`bt_search`) | **Backtracker** (`bt_exec` with `require_end = len`) |

You can inspect which engine a pattern selects at any time using `libregx::engine_name([bor]re)` or the `libregx explain PATTERN` CLI command.

---

## Engine 1: Linear-Time PikeVM (`src/vm/pike.fol`)

The PikeVM is the backbone of `libregx`. It simulates all active NFA threads in lockstep across the input, one decoded UTF-8 scalar at a time, preserving **leftmost-first** (Perl/PCRE/Rust) capture priority while guaranteeing worst-case **O(M × N)** time (where *M* is bytecode instruction count and *N* is input length).

### Key Mechanisms

- **Generation-stamped deduplication (`visited: vec[int]` + `gen`):** Each input position increments `gen`. During iterative epsilon-closure (`add_thread`), the first thread to reach a given `pc` in generation `gen` claims it; lower-priority threads arriving at the same `pc` are pruned immediately. This guarantees at most *M* active threads at any byte offset and eliminates catastrophic backtracking completely.
- **Iterative epsilon-closure with undo frames (`ClosureFrame`):** Rather than cloning the capture slot vector on every `OP_SAVE`, `add_thread` mutates a single working `slots` vector while pushing `{ is_undo = true, slot, old_val }` frames onto its explicit stack, copying `slots` only when a thread reaches a waiting/matching instruction.
- **Leftmost-first termination:** When an active thread hits `OP_MATCH` at position `pos`, `pike_search` records `best_slots`, stops scanning lower-priority threads at that position (`break`), and stops spawning new unanchored start threads—continuing only higher-priority threads that began earlier or equal and may extend a greedy match.
- **Three specialized entry points:**
  - `pike_search(prog, bytes, start_pos, anchored, want_captures)` — full leftmost-first match & capture extraction. When `want_captures == false` (used by `find` / `find_all` / `split`), only `slot_count = 2` (group `0` start/end) is tracked.
  - `pike_is_match(prog, bytes, start_pos, anchored)` — slot-free boolean matcher (`add_pc_only`) that avoids allocating or copying capture slot vectors and returns `true` on the very first `OP_MATCH`.
  - `pike_full_match(prog, bytes)` — anchored whole-input matcher using `add_pc_only` plus `min_bytes`/`max_bytes` bounds checks, returning `true` iff an `OP_MATCH` is reachable at `pos == len(bytes)`.

---

## Engine 2: On-the-Fly Lazy DFA (`src/vm/dfa.fol`)

For boolean matching (`is_match` / `is_match_at` / `set_is_match` / `set_matches`) on patterns without backtracker features or complex assertions (`^`/`$` multiline, `\Z`, `\b`, `\B`), `vm::is_match` tries `dfa_is_match` first.

### How It Works

- **Subset construction on demand:** Each `DfaState` stores its sorted NFA PC set (`nfa_pcs`), two acceptance flags (`is_match` for mid-stream matches and `is_match_eof` for matches requiring `ANCHOR_END_TEXT`), and a 128-entry ASCII transition table (`trans: vec[int]`), initialized to `DFA_UNCOMPUTED (-1)`.
- **State interning:** States are deduplicated by canonical key in `DfaCache.index: map[str, int]`. Transitions to empty NFA state sets are recorded as `DFA_DEAD (-2)`.
- **Mid-stream prefilter restart:** In unanchored mode, if the DFA enters `DFA_DEAD`, it jumps forward using `vm::find_candidate` to the next candidate byte offset before re-seeding from `pc = 0`.
- **Transparent fallback to PikeVM:** `dfa_is_match` returns an `int` tri-state:
  - `1` — definitive match
  - `0` — definitive non-match
  - `-1` — bail out and let `pike_is_match` answer

  Bail-out happens automatically and transparently if:
  1. Any input byte is non-ASCII (`b >= 128`), or
  2. The state cache reaches `DFA_MAX_STATES = 512`.

Because of this tri-state contract, the Lazy DFA delivers single-table-lookup ASCII throughput on hot paths while incurring zero memory explosion and preserving 100% Unicode fidelity via PikeVM fallback.

---

## Engine 3: Explicit-Stack Bounded Backtracker (`src/vm/backtrack.fol`)

When a pattern uses backreferences, lookarounds, atomic groups, or possessive quantifiers, finite automata cannot decide the language. `vm` dispatches these patterns to `bt_search` / `bt_exec`.

### Execution Model

- **Explicit choice stack (`choices: vec[BtChoice]`):** On `OP_SPLIT(out1, out2)`, the engine pushes `{ pc = out2, pos, undo_len = len(undos) }` and continues at `out1` (depth-first, leftmost-first). No host call-stack recursion is used for alternation or repetition.
- **Undo-log rollback (`undos: vec[BtUndo]`):** Every mutation to `slots` (`OP_SAVE`) or `loop_pos` (`OP_LOOP_ENTER`) records its previous value in `undos`. On failure, `unwind_undos` replays the undo log back to `ch_frame.undo_len` in O(mutations) time.
- **Subprogram commit & rollback:** `OP_ATOMIC` and positive `OP_LOOK` invoke `bt_exec` recursively on `prog.sub_progs[sub_idx]` with a working copy of `slots`. If the subprogram succeeds, `commit_slot_diff` applies only the changed slots to the parent `slots` *and* logs them in the parent's `undos`—so if an outer branch later fails, captures produced inside a lookahead, lookbehind, or atomic group are cleanly rolled back!
- **Empty-loop guard:** Unbounded repetitions emit `OP_LOOP_ENTER #id` at loop body entry and `OP_LOOP_CHECK #id` at loop body exit. If an iteration consumes zero bytes (`loop_pos[id] == pos`), `OP_LOOP_CHECK` fails that branch, preventing infinite loops on patterns like `(?=.*)(a*)*b`.
- **Variable-length lookbehind (`LOOK_POS_BEHIND` / `LOOK_NEG_BEHIND`):**
  1. Computes the candidate start window `[lo_s..hi_s]` from `sub.min_bytes` and `sub.max_bytes`:
     - `hi_s = pos - sub.min_bytes`
     - `lo_s = max(0, pos - sub.max_bytes)` (or `0` if `sub.max_bytes < 0`)
  2. Iterates `s` from `lo_s` to `hi_s`, skipping offsets that are not UTF-8 character boundaries (`utf8::is_char_boundary`).
  3. Runs `bt_exec(prog, bytes, s, sub.start_pc, probe_slots, require_end = pos, depth + 1)`. The `require_end = pos` constraint forces `OP_MATCH` to accept **only** when the subprogram finishes at the exact current byte offset `pos`.
- **Hard safety limits:**
  - `BT_MAX_STEPS = 2000000` — caps total VM instruction steps per `bt_exec` call so even adversarial backtracker patterns (e.g., `^(a+)+c\1` on 30 `a`s + `b`) terminate cleanly instead of hanging.
  - `BT_MAX_DEPTH = 64` — caps nested lookaround / atomic subprogram recursion depth.

---

## Cross-Engine Parity & Edge Cases

The test suite (`test/t_engines.fol`) runs a 27-pattern × 11-input cross-engine parity matrix at both `start = 0` and `start = 1`, verifying that:

- `pike_is_match`, `pike_search`, `dfa_is_match` (when non-fallback), and `bt_search` agree on match/non-match in both unanchored and anchored modes.
- `pike_search` and `bt_search` produce identical match spans (`slots[0]..slots[1]`).
- Non-UTF-8-boundary `start` offsets return `false` / `no_match()` safely across all three engines.
