# Unit AUDGR15

**AUDGR15 — fix the confirmed GLM test/Lab audit findings of R15 (Muse Wonder audit was CLEAN)**

Integrated: round 2 · product f2f366a · lab 723e1a0

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | sol-read | [[r0|Run-2026-12-16-AUDGR15-r0]] |
| 2026-12-16 | r1 | FIX | glm | [[r1|Run-2026-12-16-AUDGR15-r1]] |
| 2026-12-16 | r2 | KEEP | glm | [[r2|Run-2026-12-16-AUDGR15-r2]] |

## Handoff report (excerpt)

# AUDGR15 handoff

## 1. What landed

Neon **KEEP**. Lab (L) is `<local-path>` at `723e1a059f7e1449b827e610b1c0e4b675a108bb`. `L/docs/LOG.md:219` records `accept`. Lab commits `25e25e86b09a22a1efbf273faafbf8cd1d79a768` and `e1e81bb50338c4e4f144c97726c0cf89ef266064` by `oguirado` changed `L/tests/v/test_prepared_vm.py` (+19/−6 in r2, +194/−36 cumulative [MEASURED] from `6363d63c9f2821c07855f537d374f2daaba1d55c`). Bare lines cite that test file. Round paths are relative to `<campaign-path>`. `r1/commits.txt`, `r2/commits.txt`, `r2/review.md:3–5`.

Product (P) is `<local-path>` at `f2f366a0b7e096c7f99532c922871f1ff6b58a2d`. ISS48 updated `artifact_mode` diagnostics in `install/linux/release.py:361` and `src/bin/standpoint-install.rs:380`. Serial files match `ecba49fcc0cf5335881cfb60beae1024edccdffb`. AUDGR15 product commits and new public types, functions, traits, schema IDs and errors are AUSENTE. `P/src/run_serial.rs`, `P/src/environment.rs`, `r2/review.md:3`.

## 2. Decisions and deviations

Muse Wonder was CLEAN. GLM audited R15 at P `da252004`, L `b1df518c`. The fixes address Lab coverage and fixtures. `r0/sources.md:260`, `r1/writer.json`.

| Finding | Landed behavior |
|---|---|
| B1 | Unbuffered `send` co-delivers backlogs in `startup_flood`, `flood` and `duplicate`, removing the fixture's line-buffering race. `:47`, `r1/writer.json`. |
| M1 | `same_len` yields `VM_PIN_MISMATCH` before spawn. `twin_lock` yields `REFUSED/VM_IDENTITY_UNPROVED`, empty packet capture and no writes, fenced custody and `cleanup_unproved` until the original lock returns. `:1282`, `:1395`. |
| m1–m2 | `no_kvm` yields `kvm_unavailable` on any host in the wait-fault build. `typed_separator`, `typed_upper`, `typed_short`, `typed_long` yield `REFUSED/unsupported` with empty packets. Character-class fixtures have admissible lengths. `:1282`, `:1395`. |
| m3 | `fragment` and `late_fragment` yield `INPUT_UNCERTAIN`. `pre_fragment` refuses before input. In `next_fragment`, settlement is followed by `REFUSED/stale_probe` on the next step. Exact `evidence_digest` binds record, plan, index, proposal and ordered effect. `:1282`, `:1423`, `:1458`, `:1555`. |
| m4–m5 | `SP_SERIAL_PARENT_ORACLE` gates the legacy oracle (Neon red with `delivered`). PTY/PID checks replace constant cleanup assertions. Vacuous bounds were dropped. `:676`, `:1157`, `:1270`, `:1555`, `r2/review.md:8`. |

## 3. Seams and hooks

- Lab uses `fn send(bytes: &[u8])`, `resident_peer(self, case, arch="aarch64")`, `resident_binary(self, wait_faults=False)`, `resident_run(self, case, actions)` and `check_resident_effects(self, case)`. The scratch overlay validates source anchors and supplies `run_serial::lab::gap` as `pub(crate) fn gap(stage: u8)`. `:47`, `:270`, `:1104`, `:1174`, `:1258`, `:1528`.
- `SerialExecutor::execute_with(&mut self, index: u8, step: &Step, window: &mut StepWindow<'_>, send: impl FnOnce(&Own
