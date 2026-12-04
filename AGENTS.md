# 🤖 Maintaining BBC

> Rules for anyone (human or agent) changing this repository. Short, but every line matters.

Keep BBC's Brainfuck frontend and the BFX handoff to XAX correct. Attached documents
are reference material; the user's direct request wins. Document what exists now.
Leave unrelated working-tree edits alone.

---

## 🧱 What may live here

- **All executable BBC code is plain Brainfuck** (`><+-.,[]`): the compiler,
  bootstrap, examples and tests. No build scripts, harnesses or CI in other
  languages, and no code disguised as metadata. Markdown, licenses, exact binary
  fixtures and evidence JSON are fine.
- [`stream_chunks.bf`](compiler/stream_chunks.bf) owns public source filtering.
  [`compiler.bf`](compiler/compiler.bf) is the private bounded seed, and
  [`frame_source.bf`](bootstrap/frame_source.bf) its text framer. Read the
  contracts and [tape notes](compiler/compiler.bf.notes.md) before editing any of
  them, and don't duplicate their algorithms.
- Comments must not contain the eight instruction characters. `#` is only a
  visual habit; whitespace is ignored.
- **XAX owns** graph import, verification, native code, ABIs, platform glue and
  packaging. Do that work in the XAX repository, following its `AGENTS.md`, as
  canonical semantic graphs changed through verified expected-root transactions.
- Use the existing generic Python bootstrap utilities unchanged, and say so. No
  Python BFX logic and no BBC ELF/PE/JNI/APK backends. If XAX lacks something,
  make a narrow canonical XAX change or record the blocker.
- Seed interpreters and test drivers live outside BBC. They may run programs and
  compare output, but never supply production parsing or translation.

---

## 📐 Contracts

- Read the [BFX spec](docs/02_BFX_CONTRACT.md), [profile](docs/01_BRAINFUCK_PROFILE.md),
  [bootstrap](docs/04_BOOTSTRAP.md) and [status](docs/05_STATUS.md) first.
  Keep semantics, framing, ownership and failures unless a tested change is intended.
- One format: magic `42 46 58 00`, id `03`, profile byte, body, `FF` END, `.bfx`; no count field.
  Exactly that id is emitted and accepted. No legacy decoder or fallback. All levels,
  sizes and targets share it.
- **BBC's driver is always XAX's current production driver.** The XAX driver inside `bbc.exe`
  (`compiler/integration/bfx/bbc.xax` in XAX) is the current `xax_compiler_driver_general.xax` plus
  only the Windows hosting layer: process entry, file I/O and lazily committed views. Never patch a
  separate driver copy. Whenever XAX's production driver changes (a new evolution ledger transaction or
  seed rotation), rebuild BBC's driver from it, rebuild `bbc.exe`, and rerun BBC's checks before using it.
  [`XAX_PIN.json`](XAX_PIN.json) is the one record of the XAX commit and the `bbc.exe` hash BBC uses;
  move it by pull request once those checks pass.
- Keep interfaces narrow: the frontend knows nothing about XAX storage, native
  ABIs or OS APIs. Apply SRP, DRY, KISS and YAGNI. No speculative layers.
- Change formats only through an explicit, unambiguous migration. Every target must
  keep identical Brainfuck semantics and failures.
- BBC owns semantic optimization and its proofs. XAX owns graph and machine-code
  optimization.
- The borrowed-view decision core is private. Its typed caller proves initialization,
  lifetimes and non-aliasing; raw pointers prove nothing.
- Keep the repo small: generated files go in ignored `build/`, recovery data outside the repo.

---

## 🎯 Current scope

- **Required targets:** Android ARM64 and Windows x86-64. Linux is optional;
  cross-compiling alone is not target execution.
- **Limits:** the bounded seed takes 65,533 bytes, 3,840 instructions and depth 255.
  The public entry takes 256 MiB, 268,435,456 instructions before folding and depth 32,768.
  These are fixed budgets, not growth. The program tape is 2,147,246,080 cells (2 GiB − 232 KiB),
  committed only as touched; input and output stay 65,536 bytes. The tape edge is
  XAX's x86-64 bound encoding ([XAX OI-52](https://github.com/MrxSiN/XAX/blob/main/XAX_OPEN_ISSUES.md)).
- **`fold.bf`** trusts validated primitive instructions plus a zero byte. It doesn't
  validate untrusted input. XAX's decoder validates its output; discard failed prefixes.
  `compile_bfx` falls back to the O0 record whenever folding fails or doesn't fit.
- **Native compile.** `bbc.exe compile` is fully native and runs in one process: bind
  in-process, then the driver's edit, resolve and build. It commits its large
  views only when they're touched and checks each graph once per compile.
  [`bbc.exe`](docs/25_NATIVE_COMPILE.md) is built by XAX's own pinned compiler from
  the rebuilt driver, not by the generic SDK. Runs under Wine or qemu are not device
  runs; new artifacts need real Pixel and Windows execution.
- **Biggest open costs:** generated-code speed on compute-heavy programs and build
  lowering ([benchmarks](docs/08_BENCHMARKS.md)).
- **Still open:** Android off-main-thread worker for unbounded programs, `fold.bf`
  int32 rules, Android-hosted compiler and growable frontend/importer
  buffers. Decisions take packed lengths, so Windows builds use XAX's register path
  (2026-10-31). M8 is not achieved.
- **ARM64 note:** XAX OI-49 (large composite returns) is still open. The importer
  avoids it with scratch outputs and small results.
- **Preserve** full tape reset, rejected-length-before-reset, checked accesses and
  first-crossing movement failures.

---

## ✅ After changing code

- Check annotations, exact fixtures, size and depth limits, independent
  interpretation, bootstrap byte identity and execution on affected targets.
- For optimizations, add positive, negative, nested-loop, wrapping and bounds tests
  with complete buffers and guards.
- Use EXECUTED, MEASURED, PROTOTYPE, UNIMPLEMENTED and BLOCKED precisely. Record
  hashes, devices, tools and bootstrap dependencies.
- Follow the [measurement plan](docs/06_PERFORMANCE_PLAN.md) before claiming any
  win. Keep historical snapshots and pinned competitors as they are.
- O0 stays the correctness baseline. O1 never rejects a size O0 accepts. Fast
  paths fall back to exact behavior when a precondition fails.
- Emulator runs are not device runs: without a real Windows host or Pixel, report
  BLOCKED. Report each change as files changed, equivalence argument, tests,
  measurements and remaining risks.

---

## 📝 Docs and evidence

- Keep README, docs, compiler notes and fixture READMEs consistent. Use relative
  links inside BBC and revision-pinned links into XAX.
- `docs/` files use a two-digit prefix (`01_…`). Keep the README index and links in
  sync with any rename.
- **Evidence JSON is immutable.** Add a new report for a new run; never relabel or
  rehash old ones. [Status](docs/05_STATUS.md) is the index.
- Retired-format reports and superseded snapshots were removed at the user's
  request and archived outside the repo ([cleanup record](evidence/format_cleanup.json));
  git history keeps them too. Don't relabel old measurements as BFX results.
- When editing docs, check links, binary examples, limits, hashes and evidence counts.
  Doc-only work must not touch executable source, fixtures or evidence bytes.

<!-- ecosystem-policy v1 (2026-11-13): identical in every MrxSiN first-party repository. Change it everywhere in one coordinated set of PRs, never in one repository alone. -->
## Ecosystem rules (v1)

Shared by MrxSiN's first-party repositories. Any other rule in this file that is stricter or more specific to this repository wins.

- **Who owns what.** XAX owns the semantic graph, verifier, compiler, ABIs, backends, targets and artifacts. BBC owns the Brainfuck frontend, BFX and Brainfuck-specific optimization. XAX-MCP owns MCP transport, tool schemas, sandbox and permissions. Dependencies point one way: consumers -> XAX-MCP / BBC -> XAX.
- **New production logic** is XAX, or Brainfuck + XAX, wherever the toolchains reach the target; this repository's own language rules say where that is. Existing code in other languages is tracked migration debt, not permission to add more. Declarative config, assets, fixtures and licenses are not code to convert.
- **Upstream first.** When a toolchain lacks something this repository needs: reproduce it on the toolchain's latest `main`, search its issues and PRs, then fix a small bounded gap with a PR in the owning repository, or open (or link) an issue for a large one and mark only the affected work blocked-upstream. No consumer-side shims, private toolchain forks or local toolchain patches.
- **Pins.** Build against exact toolchain commits, recorded in one machine-readable place. Check the toolchains' latest commits before nontrivial work; move a pin by reviewed PR once checks pass, and write down why when an older pin stays.
- **No hardcoding** of secrets, personal or machine paths, toolchain locations, obfuscated host names or version-specific offsets. Machine-local paths belong in your own `~/.claude/CLAUDE.md` or `CLAUDE.local.md`, never in the repository. Specification constants (opcodes, ABI layouts, protocol markers, security limits) are fine when named and documented.
- **Design.** SOLID, DRY, KISS, YAGNI, Law of Demeter, Boy Scout Rule and Separation of Concerns, applied with judgment. They never override correctness, safety, verified state or evidence quality.
- **Evidence.** Report only what actually ran: EXECUTED, MEASURED, NOT RUN or BLOCKED, with the reason. Emulator, Wine or qemu runs are not device runs. Never rewrite old evidence; add new.
- **Git.** Work on a branch from the default branch and land it by pull request; the owner reviews and merges. No force-push to the default branch, no history rewrites. No AI attribution in commits, PRs or comments; commits use the repository's git identity. PR titles say what changed in plain words.
- **Security.** Report vulnerabilities privately, never in a public issue. Never print or commit tokens.
<!-- /ecosystem-policy v1 -->
