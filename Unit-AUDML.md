# Unit AUDML

**AUDML — fix the confirmed findings of the independent audits of ML**

Integrated: round 1 · product 94ea24f · lab 4820628

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-AUDML-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-AUDML-r1]] |

## Handoff report (excerpt)

# AUDML handoff

Round evidence under `<local-path>`.

## What landed

`DELIVERED=e5414bad65bd9e7713d9e1c5e671aa8aa6bad1fd,0d77ee9a58db0d79b71cbc3ccbe908cda60a9c80` pairs the CL5RUN Product baseline with the AUDML Lab tip. The AUDML Product diff was empty [MEASURED]. Lab `<local-path>` merged the tip via `df38cde248fac2d329fd158bfbc424bf671c2dfa`. Lab coordinates use `4820628f106670b8f013b1c696f5f88931f69a5b`, where `docs/LOG.md:183` records `accept`. Code landed in `tools/land_measure.py` and `tests/test_land_measure.py`. `r1/commits.txt`, `r1/writer.json`.

Product `<local-path>` pin `94ea24fb7f461b4e4a6ac327954ccf89c83462c6` integrates AUDR01. Its changes include `Claim`, `Custody` and claim-bound `Reply` codecs (`src/run_protocol.rs:580`, `:688`, `:946`) and the `standpoint.run.req/v1`, `standpoint.run.reply/v1` contracts (`contracts/standpoint-run-v1.schema.json:27`, `:378`).

## Decisions and deviations

Muse's findings at Lab `7336aba7cade5f236f0854157e9f3572adcaba9e`, Product `42c827c043069a3964bfc8f58a8683507a582f0b` drove verdict recomputation, a preflight gate plus host samples bracketing timing, and lease teardown on EOF or deadline. `RUSAGE_CHILDREN` credits the timed child's full reaped CPU. `r0/sources.md:234`, `tools/land_measure.py:438`, `:641`.

GLM F1/F2/F3/F4/F6 pin case execution, FIFO, CPU ceilings, SSH and closed-issue dedup. F5 logs were outside scope. `r0/review_src.md:1388`, `r0/writer.json:1`.

## Seams and hooks

- `main(argv=None)` takes `--unit U --rev SHA --surface S [--product PATH] [--<x86-host>] [--issue-mode {report,open}]`. It emits `land.v1` with `gb10` and optional `<x86-host>`. Every requested lane must pass. `tools/land_measure.py:797`.
- `verify_cases(row, surface, revision, <x86-host>, reason, *, build=None)` pins `CORE_CASE` plus `SURFACES[surface]`, `revision`, `cargo_lock_sha256`, `test_binary_sha256` and <x86-host> `wheel_sha256`. `run_cases(work, surface, revision)` rehashes the `build.json` binary and checks libtest output. `tools/land_measure.py:26`, `:137`, `:403`, `:426`.
- `run_prodesk(work, surface, revision, run=command)` sends the runner and shallow `product/.git` to `<x86-host>` (`BatchMode=yes`, `StrictHostKeyChecking=yes`). `verify_prodesk(row, surface, revision)` checks `timed.owned_cpu_ns`, `timed.preflight`, `timed.witness`. `tools/land_measure.py:502`, `:544`.
- `supervise_phase(args, incoming, deadline, *, timed=False)` feeds `cpu_witness(before, after, ticks, *, owned_cpu_ns=None)`. `tools/land_measure.py:270`, `:641`.

## Tests added

From Lab. `r1/writer.json:1`.

```bash
STANDPOINT_PRODUCT=<local-path> taskset -c 0-11 python3 -B -m unittest discover -s tests -p test_land_measure.py -v
```

`AuditRegressionTests`, `FifoTests` and `RunnerTests`. `tests/test_land_measure.py:56`, `:308`, `:561`.

```text
test_bad_la
