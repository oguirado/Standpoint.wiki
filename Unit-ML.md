# Unit ML

**ML — measure-on-land runner (Lab tool)**

Integrated: round 1 · product 42c827c · lab 7336aba

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-ML-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-ML-r1]] |

## Handoff report (excerpt)

# ML handoff

Round paths use `<campaign-path>`.

## What landed

- Product `42c827c043069a3964bfc8f58a8683507a582f0b` (`<local-path>`) is TMP2. ML's diff was empty. TMP2 touched `docs/RUNBOOK.md:7`, `src/environment.rs:1489`, `standpoint/cli.py:1837`, `standpoint/coordinator.py:736`. `r1/writer.json`
- Lab `7336aba7cade5f236f0854157e9f3572adcaba9e` (`<local-path>`) integrates `8c1fca5bca34211f89001e9a125643b4ba22bb52`. Files are `tools/land_measure.py`, `tests/test_land_measure.py`, `docs/runbooks/seal-measurement-run.md:166`, `docs/LOG.md:176` (`accept`). `r1/commits.txt:1`

## Decisions and deviations

Untimed GB10 uses `systemd-run --user --scope -p MemoryHigh=6G -p MemoryMax=8G taskset -c 0-11` [TARGET]. <x86-host> `ssh <x86-host>` → `sp-x86-2404i`, build CPUs 0–2, smoke/timed CPUs 1–3 [TARGET]. Host R1 counts Docker. Strategy tightens ≤2% foreign CPU to ≤1%, with ≤25% per process [TARGET]. `r0/sources.md:165`, `tools/land_measure.py:176`, `:315`, `../STRATEGY_RUN.md:151`

## Seams and hooks

Lines here use `tools/land_measure.py`.

- `main(argv=None)` takes `--unit U --rev SHA --surface S [--product PATH] [--<x86-host>] [--issue-mode report|open]`. Use a full lowercase SHA. Checkout defaults to cwd. Pass/fail exits `0`/`1` [CITED]. `land.v1` stdout keys `schema,unit,rev,surface,pass,duration_ns,lanes,issues` (:450, :480).
- `lanes.gb10` and optional `lanes.<x86-host>` hold `pass,cases,build` and optional remote `timed.preflight`. Build keys `revision,cargo_lock_sha256,test_binary_sha256` and remote `wheel_sha256`. Case keys `case,pass,reason,duration_ns` (:233, :266, :295).
- `fifo_ticket(path)` at `/var/lock/standpoint-land-<x86-host>.lock` yields `Ticket(fd, position)` with `try_turn(self)` and `wait(self, pause=time.sleep)`. Hold for build → untimed smoke → `await_quiet(sample=read_cpu, pause=time.sleep, ticks=None)` → timed smoke. `CpuSample(at, total, idle, processes)` records host counters. Busy samples wait. Invalid samples raise `cpu_sample_invalid` (:39, :50, :101, :133, :176, :339).
- `run_case(binary, case, env, *, cwd=None, run=command)` requires an exact passing witness. `SURFACES` supports `product`, `program`, `browser`, `visual`, `vm`, `ipc`. All run `smoke_packed_rgb_extent`. `product` runs core only (:24, :266).
- `handle_issues(unit, lanes, mode)` reports both phases with `case,reason,fingerprint,status` for `test_failed`, `case_execution_failed`, `case_unwitnessed`. `issue_body(unit, case, reason)` emits allowlisted text starting “This issue was opened by an AI (LV orchestrator).” Fingerprint is SHA-256 of JSON `[unit, case, reason]`. `open_issue(body, unit, case, reason, lock, run=command)` refuses changed text (`issue_body_refused`). Default `report`. `open` uses `gh` in `oguirado/Standpoint`, label `land-measure`, with `opened` or `duplicate` (:34, :374, :418).
- Lane errors include `revision_unavailable`, `revision_mismatch`, `test_artifact_mismatch`, `gb10_sc
