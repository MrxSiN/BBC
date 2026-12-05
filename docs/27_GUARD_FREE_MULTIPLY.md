# ✖️ Guard-free multiply loops (design)

> `[->+<]` should cost what Awib's `p[1] += p[0]; p[0] = 0;` costs: no branch.

**State: MEASURED, NOT SWITCHED ON (2026-12-05).** XAX's decoder and importers take `05`
([XAX#296](https://github.com/MrxSiN/XAX/issues/296), ADR-446). With the `fold.bf` change (branch `gmul-05`) in `bbc.exe`, every
program gives the same output, but `-O1` is slower: mandelbrot 874 → 1,031 ms, factor 111 → 121 ms (Windows 11,
best of 9). XAX's code for each GMUL costs more than the guard it removes, so `main` keeps the guarded form until
that code is cheaper.

---

## 🔍 Why

[`fold.bf`](10_FOLD_OPTIMIZATION.md) turns every simple counted loop into `[ MUL… CLEAR ]`. The brackets
are a guard: they keep the MUL bounds checks conditional on the counter being non-zero, as in the
original loop. That guard is a data-dependent branch, taken or not depending on the counter, so it
mispredicts in the hot loops. mandelbrot has 221 of these guards; Awib emits the same loops with no
branch.

**Measured 2026-12-03, Windows 11, Ryzen 9 5900HS, best of 7 runs, all outputs correct:**

| mandelbrot | ms |
|---|---:|
| BBC `bbc.exe` release 0049, O1 | 949 |
| BBC's O1 record translated to C, gcc 16.2 `-O2`, no bounds checks | 596 |
| The same, with the 221 guards removed | **396** |
| Awib's C, the same gcc | 391 |

| factor | ms |
|---|---:|
| BBC `bbc.exe` release 0049, O1 | 118 |
| BBC's O1 record as C, no checks | 88 |
| The same, guards removed | 82 |
| Awib's C | 83 |

- 🎯 Once the guards are removed, BBC's folded program is exactly as fast as Awib's under the same C
  compiler. The rest of the gap (596 → 949 ms) is XAX's code generation: a checked address per access,
  copies around each MOVE, and reloads right after stores.
- 🚫 Dropping guards only where straight-line code before or after the loop already checks every
  target is exact with no new opcode, but it covers only 165 of the 221 guards (596 → 525 ms). The
  hot guards sit in stride-9 walking loops, where the previous iteration did the check.
- 🧪 Method: the C translation maps each BFX instruction to one statement on a `unsigned char *`
  tape pointer. It is a measurement tool, not part of BBC; the scripts were scratch files.

---

## 📦 The opcode

| Bytes | Meaning |
|---|---|
| `05 d k` | GMUL: if cell `p` is non-zero, bounds check `p+d` (status 1), then cell `p+d` += cell `p` × `k`. If cell `p` is zero, nothing happens and nothing is checked |

- `d` and `k` are read exactly as for MUL (`02`). Byte profile only. In profile `01` it is invalid
  (decoder status 5), like MUL.
- It is MUL whose check is conditional, so no branch is needed: XAX fails when
  `(address >u E−1) and (cell p ≠ 0)`, and the access goes through the same masked address as every
  other access. When the counter is zero it adds 0 to a cell, even if that cell is off the tape; the
  mask keeps that store inside the tape.
- Its failure branch is only taken when the program really fails, so it is always predicted.
- The format id stays `03`. Old records mean what they meant. A record with `05` fails on a decoder
  that predates it with status 5, as for any unknown opcode.

## 🪗 What `fold.bf` emits

| Before | After |
|---|---|
| `[ 02 d k … 00 ]` | `05 d k … 00` |
| `[ … 03 d … 00 ]` | `… 05 d 00 … 00` |

Each MUL becomes a GMUL with the same operands and each CHECK becomes a GMUL with `k = 0`, in the same
order. The brackets go. A body that only touches the counter is still a bare `00`. Every other loop is
unchanged.

## 🛡️ Why it is exact

Let `c` be the counter, cell `p`. No GMUL in the group targets `d = 0`, so `c` doesn't change until
the CLEAR.

- **`c = 0`.** The original skips the loop body. Every GMUL does nothing and checks nothing, and CLEAR
  writes 0 to a cell that already holds 0. Same tape, same status. Cell `p` is already on the tape.
- **`c ≠ 0`.** The original runs the body exactly once (it ends with CLEAR, so the loop test fails).
  Each GMUL makes the same check, in the same order, and the same addition as the MUL or CHECK it
  replaces. CLEAR is the same.
- No I/O sits inside a group, so status and output are unchanged in both cases.

## ✅ Tests before it is switched on

- Decoder fixtures: `05` accepted in profile `00`, rejected in profile `01` (status 5), truncated
  operands rejected.
- Exact `fold.bf` fixtures for every guarded form in [fold-cases.json](../tests/bfx/fold-cases.json),
  updated to the new bytes.
- Against an independent interpreter: zero and non-zero counters with targets off both tape edges,
  `k = 0` checks, counter steps +1 and −1.
- All 93 programs at O0/O1 on both targets, then the [benchmarks](08_BENCHMARKS.md) on Windows 11 and
  a Pixel 8 Pro, recorded as new evidence. Kept only if run time improves, per the
  [measurement plan](06_PERFORMANCE_PLAN.md#-for-each-optimization).

## 🧭 Where each piece lives

| Piece | Owner |
|---|---|
| This design, the opcode in the [BFX contract](02_BFX_CONTRACT.md), `fold.bf`, fixtures | BBC |
| Decoder and importer handler for `05` (Windows x86-64 and Android ARM64) | XAX |
| Rebuilding `bbc.exe` with the new `fold.bf` and importer | XAX release, then BBC's pin |
