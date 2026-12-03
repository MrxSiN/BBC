# 🧪 Public compilation regressions

> Edge cases for the one public entry point, plus two very deep programs.

Each `.request` is exact `length:u32 | source | 01` data for the
[unified interface](../../docs/21_UNIFIED_COMPILATION.md), placed at source/work offset
65,531. Put the actual frame length at offset 0 and the level at offset 4.
[cases.json](cases.json) has the expected status at O0 and O1. Failed calls return
length 0; never publish their buffers.

| Cases | Must return | Why |
|---|---|---|
| Two old-edge cases (1,048,577 commands) | 2 (brackets) | Under the 256 MiB budget their bracket error decides |
| Two exact-capacity cases | 2 (brackets) | Capacity is fine, brackets aren't |
| Empty and binary cases | Exact valid BFX | Framing |

The first two rows sat at the 1,048,576-command budget of XAX release 0037 (1,048,577 overflowed with status 3
even after a bracket error). Since XAX release 0047 the budget is 268,435,456 commands; a fixture at that edge
would be 256 MiB and is not in the repository (its run is NOT RUN, [evidence](../../evidence/xax_pin_0047_2026-11-30.json)).

---

## 🕳️ Depth 512

`deep_nesting_512` has a `.bf` source and an expected O1 `.bfx` (BFX `03`, profile `00`, from `fold.bf`):

- **Zero-entry** prints `01`.
- **Active** enters all 512 loops, runs the innermost body three times and prints `03 02 01 00`.

Both pass the native frontend at O0 and O1, and their Android builds run on a Pixel 8 Pro
([native Android lowering](../../evidence/native_android_lowering.json)). O0 keeps primitives,
so its record differs from O1 while using the same BFX format.

---

## 🧵 Large real programs

[threadshideads.json](threadshideads.json) is the O0/O1 regression set for the
[budget](../../docs/16_SCALABILITY.md): ThreadsHideAds' six policy programs (69,343 to 296,307
commands), named by commit and SHA-256 rather than copied here. Each must pass `check` and
`emit-bfx` at O0 and O1 with the instruction counts and record hashes listed. O0 keeps every
command; O1 folds them to 9,077–104,371 instructions.
