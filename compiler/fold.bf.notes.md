# 🪗 fold.bf — offset and loop folding pass

> O1 in one pass: folds every straight segment into offset instructions and every
> simple counted loop into a guarded multiply form.

| | |
|---|---|
| Role | The public compiler's O1 pass, run by [`compile_bfx`](../docs/21_UNIFIED_COMPILATION.md) on the whole validated body in one call |
| Size | 11,613 bytes, 5,747 instructions |
| Raw SHA-256 | `e5526f4de80c4aa3ca2a6c7a36006536e8b661d3cfefdb9ad163a5c12c8955f8` |
| Filtered SHA-256 | `74710779451d6f50bf877b80ac22d30bab377d1e79093417b946d02bb3d93783` |
| Output | A [BFX](../docs/02_BFX_CONTRACT.md) body (for profile `00` the same bytes as in id `02`); XAX adds the header and `FF` |
| Fixtures | [tests/bfx/fold-cases.json](../tests/bfx/fold-cases.json) |

**Input:** one profile byte (`00` byte cells, `01` checked int32 cells), validated primitive
instructions (only the eight commands), then a zero byte or end of input. It trusts its input; run it only after `stream_chunks.bf`
accepted the source.

---

## 🗺️ Tape

A window of 256 slots mirrors the program tape around the start of the current
segment (slot 128 is offset 0), plus a guard slot on each side. Each slot has 16 cells:

| Cell | Meaning |
|---|---|
| 0 A | 1 for window slots, 0 for guards |
| 1 V | Visited in this segment |
| 2 D | Net change of that cell, mod 256 |
| 3 I | The slot's offset as a signed byte |
| 4 E | 1 on the edge slots 0 and 255 |
| 5 CK | A turning point was left here; for int32 cells, the changes of this cell are negative |
| 6 NC | 1 on every window slot except the cursor |
| 7–10 | RUN (2 for int32 cells), pending `[`, last move left, last move right (travel with the cursor) |
| 11–15 | Move/bracket flag, kind, three temps |

Moving the program pointer moves the cursor one slot, so `<`, `>`, `+` and `-` cost a
few steps each and nothing is copied. The highest cell used is 4,127.

---

## 🔁 What it emits

A **segment** is a run of `+ - < >` between loops and input/output. At its end the
pass walks the visited slots left to right:

- a nonzero net change → `01 d k` (ADD);
- an unchanged turning point → `03 d` (CHECK);
- a nonzero final offset → `04 n` (MOVE).

`[`, `]`, `.` and `,` end a segment and pass through. Reaching an edge slot ends the
segment early, so every offset fits a signed byte.

A loop whose body is one segment, returns to offset 0 and changes the counter by
exactly +1 or −1 becomes `[ MUL/CHECK … 00 ]`: each other cell gets `02 d k` with
`k` = its change (counter −1) or minus its change (counter +1), then CLEAR. A body
that only touches the counter becomes a bare `00`. Anything else (`[--]`, `[>]`,
nested loops, I/O, a moving counter) stays a real loop.

### Int32 cells

A segment also ends, and the byte that ended it starts the next one, when

- the direction changes, or a cell is changed after a move left;
- a cell's changes change sign, or reach 127 (a single `k` never needs −128).

Four extra kinds do this: 10 to 13 are `+ - > <` that flush first. Only `[-]` folds, to `00`; `[+]` and every
transfer loop stay loops. `compile_bfx` in XAX passes the profile byte.

---

## 🛡️ Why it is exact

- **Arithmetic.** Each cell's changes in a segment commute; their sum mod 256 is
  its net change. The pointer is never read inside a segment.
- **Bounds.** A segment path first leaves the tape, if at all, at an extreme. Every
  extreme is a turning point or the end, and each is checked by an ADD, CHECK or MOVE
  at that offset; every check lies on the original path. A segment has no I/O, so
  failing at a check instead of at the first crossing returns the same status and
  output, and tape contents after a failure are not observable.
- **Loops.** With counter `x ≠ 0` and step ∓1 the body runs exactly `x` (or `256 − x`)
  times and leaves the counter 0, adding `x·Δ` (or `−x·Δ`) to every other cell. The
  guard `[ … ]` keeps the checks conditional on entering. Steps of ±2 or more are
  never folded: they may not terminate.

- **Int32.** Within a segment each cell is changed in one unbroken stretch, all in one direction of the
  tape, so the ADDs run in the program's order. Changes of one sign peak at their total, so one checked ADD
  fails exactly when a step would. A bounds check at a cell comes before its changes in both programs.

## 🧪 Checks

- 37 exact fixtures (19 byte, 18 int32), each matching an independent interpreter on 3 tape sizes. The byte
  outputs are unchanged from the pass before the profile byte.
- 8,628 random programs (2026-12-23): the byte output equals the previous `fold.bf`'s on all; the int32 output
  agrees with the source on status, output and tape in 101,199 runs with lowered cell limits.
- 3,300 random programs (up to 400 instructions, tapes of 8 to 4,096 cells, long moves
  near both edges): all 2,921 that terminate within the step budget match the reference.
- All 17 benchmark programs match their expected output after folding.
