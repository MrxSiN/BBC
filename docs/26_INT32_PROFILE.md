# 🔢 Checked 32-bit cell profile (design)

> A second cell profile next to the byte profile: signed 32-bit cells that fault
> instead of wrapping. Asked in [BBC#15](https://github.com/MrxSiN/BBC/issues/15).

**State: PARTLY IMPLEMENTED (XAX release 0049, 2026-12-02).** BFX `03` is the format
for everything, and `bbc compile|bind|emit-bfx … --cells int32` runs checked int32 cells on
`windows-x86_64` and `android-arm64` (statuses 4 and 5, every step checked). `fold.bf` has the
int32 rules below since 2026-12-23, and XAX's side of folding and of the callback targets is in
[XAX#479](https://github.com/MrxSiN/XAX/pull/479) for release 0060. The pinned `bbc.exe` (0059)
has neither yet: there an int32 record is the unfolded `-O0` body and the callback targets decline
the flag, until [`XAX_PIN.json`](../XAX_PIN.json) moves. XAX's side:
[INT32.md](https://github.com/MrxSiN/XAX/blob/main/compiler/integration/bfx/INT32.md).

---

## 📜 The language

Everything not listed here is as in the [byte profile](01_BRAINFUCK_PROFILE.md).

| Thing | int32 profile |
|---|---|
| Cell | Signed 32-bit, −2,147,483,648 … 2,147,483,647, all start at zero |
| `+` `-` | Each one is checked on its own. A result outside int32 fails with **status 4**; the cell keeps its old value. Cells never wrap |
| Tape | The same 2,147,246,080-byte view, so 536,811,520 cells, committed as touched |
| Input `,` | Stores the next byte as 0 … 255. After the end of input, stores 0 |
| Output `.` | A cell outside 0 … 255 fails with **status 5**. That check comes first; then, as before, status 2 if output space has run out |
| Loops, moves, brackets | Unchanged, including first-crossing movement failures |

- 🔁 `[-]` on a negative cell counts down to −2,147,483,648 and then fails with
  status 4. `[+]` does the same on a positive cell. Both still terminate.
- ♾️ Programs may still loop forever. A liveness budget (BBC#15, item 6) belongs to the
  host that runs the program, not to this profile.

### Statuses of `run_decision`

Statuses 0 to 3 are unchanged. There are two new ones, and the byte profile can never
return either:

| Status | Meaning |
|---|---|
| 4 | A cell would leave int32 |
| 5 | `.` on a cell outside 0 … 255 |

In the callback form, 4 and 5 already mean something else, so the two are **7** and **8** there
([CALLBACKS.md](https://github.com/MrxSiN/XAX/blob/main/compiler/integration/bfx/CALLBACKS.md)).

The reset rule is unchanged: the decision clears the first 65,536 tape *bytes*
(16,384 cells), and the host supplies a fresh, zeroed tape.

---

## 📦 Format migration: BFX `02` → `03`

The profile changes what every body means, so it has to travel inside the record. If
it travelled beside the record, an int32 body could be imported as a byte program.
There is still **one format**. Id `03` replaces `02` for every level, size and
target, the same way `02` replaced `01`.

```text
Success: 42 46 58 00 | 03 | profile | 00     | body | FF
Failure: 42 46 58 00 | 03 | profile | status
```

| Byte | Field | Value |
|---|---|---|
| 4 | Format id | Exactly `03` |
| 5 | Profile | `00` byte cells, `01` checked int32. Any other value is rejected |
| 6 | Producer status | As before |

- ✅ A success is the 7-byte header, the body and `FF`, so the body length is the
  record length minus 8. A failure is exactly 7 bytes.
- 🔤 **`k` is read as a signed byte** (−128 … 127) in both profiles. Byte arithmetic is
  modulo 256, so every existing byte body means the same thing. Only the byte-profile
  description changes.
- 🚫 Once XAX's decoder takes `03`, it rejects `02`, and decoder status 2 still means
  "unsupported id". Recompile old sources; don't patch headers.
- 🆕 Decoder status **7**: unsupported profile.

### Instructions in profile `01`

| Bytes | int32 meaning |
|---|---|
| `+` `-` | Checked ±1 |
| `00` | CLEAR, only as the fold of `[-]`: a negative cell fails with status 4, any other cell becomes 0 |
| `01 d k` | ADD: bounds check `p+d` (status 1), then cell += `k`, checked (status 4) |
| `02` | **Invalid** in profile `01` (decoder status 5). MUL stays byte-only for now |
| `03 d`, `04 n` | Unchanged |

---

## 🪗 Folding under int32

The byte rule (net change mod 256 per cell, one segment per stretch of moves) is not
exact here. `+` then `-` on a cell at 2,147,483,647 fails, but the net change, 0, does
not. Once both a move and an overflow can fail inside one segment, the order of the
two failures matters too. `fold.bf` gets one profile byte in front of its input and,
for profile `01`, two extra rules that end a segment:

1. **Turning point.** An int32 segment moves in one direction only. Each cell is then
   visited in one unbroken stretch, and the ADDs come out in path order. Every bounds
   check and every overflow check happens in the same order as in the original program.
   `fold.bf` writes a segment from left to right, so one that moves left also ends at the
   first cell it changes.
2. **Sign change or `|k|` = 127.** Within a segment, a cell's changes all have one sign
   and fit a signed byte. Partial sums of a monotonic run peak at the total, so one
   checked ADD fails exactly when some original step would fail.

`[-]` becomes CLEAR with the semantics above. `[+]` and every multiply loop remain real
loops in profile `01`.

- **Why MUL waits.** In `[->+>+<<]`, the first target can overflow in iteration 3
  while the second target is off the tape in iteration 1. The original program fails
  with status 1. A per-target MUL that checks the whole product would fail with
  status 4. An exact int32 MUL has to check every bound and the first step before it
  does the full products. That needs its own proof and tests
  ([optimization proofs](07_OPTIMIZATION_PROOFS.md)) before it is switched on.
- O0 stays the correctness baseline. When folding fails, the O0 record is used, as
  in the byte profile.

---

## 🧭 Where each piece lives

| Piece | Owner | Change |
|---|---|---|
| This profile, BFX `03`, fixtures | BBC | Docs, `tests/bfx` fixtures re-emitted with id `03`, profile `00` |
| `fold.bf` profile byte and the int32 segment rules | BBC | Brainfuck, plus notes and fixtures |
| `compiler.bf` (bounded seed) | BBC | Emits `03 00`. The seed stays byte-only |
| Decoder, importer, int32 lowering, statuses 4 and 5 | XAX | `bfx.xax`, `import_bfx.xax`, native code for both targets |
| Profile choice on `compile_bfx` and `bbc.exe` (for example `--cells int32`) | XAX driver | Through the production driver, rebuilt into `bbc.exe` |

The migration is one step in both repositories. XAX lands decoder `03` together
with the `02` rejection, BBC re-emits every fixture, and then [`XAX_PIN.json`](../XAX_PIN.json)
moves.

---

## ⚖️ Known differences from the G29 reference interpreter

The [G29 driver](https://github.com/MrxSiN/logitech-g29-standalone-driver/blob/main/docs/AOT.md)
defines its own semantics. Per-step checking was chosen over G29's run totals
(2026-11-29): it is plain Brainfuck, and an independent interpreter needs no run
grouping. The other rows are still open decisions for the owner:

| G29 | This design | Visible when |
|---|---|---|
| A run of `+`/`-` is one checked operation; a run that cancels does nothing | Every step is checked | A cell is within a run's length of the int32 edge |
| A run of `<`/`>` is one move; a run that cancels does nothing | First-crossing failure | A cancelling move run touches the tape edge |
| 131,072-cell tape | 536,811,520 cells | The program goes past cell 131,071 |
| `,` value above 255 faults; shutdown (−1) stops the program | `run_decision` has no host reads | Only in a streaming host (XAX, BBC#15 item 3) |
| 100,000 loop iterations between reads | None | Only in a streaming host |
| Source allows only commands, CR and LF | Other bytes are ignored | Never for a valid G29 source |

---

## ✅ Tests before this is switched on

- Exact BFX `03` fixtures for both profiles: empty, `+`, `-`, `[-]`, an unmatched
  bracket, a bad profile byte, and `02` rejected.
- int32 tests against an independent interpreter, each with complete buffers and
  guards: overflow at both edges, `+-` at the maximum, `[-]` and `[+]` on both signs,
  `.` at −1, 0, 255 and 256, moves at both tape edges, a turning point inside an
  overflow run, nested loops, and the order of status 1 against status 4.
- No byte-profile fixture output changes except the header bytes.
- Execution on Windows x86-64 and Android ARM64 devices, recorded as new evidence.
