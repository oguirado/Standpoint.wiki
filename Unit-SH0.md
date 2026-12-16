# Unit SH0

**SH0 — Lab shadow comparator, active canary harness and mutant suite**

Integrated: round 1 · product 8b551d7 · lab 2d69d76

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [r0](Run-2026-12-16-SH0-r0) |
| 2026-12-16 | r1 | KEEP | sol-read | [r1](Run-2026-12-16-SH0-r1) |

## Handoff report (excerpt)

# SH0 handoff

## 1. What landed

Code pins [MEASURED]. Round receipts under `<campaign-path>`.

- `<local-path>` `8b551d71bddebebde32bf6d6f5b8b6d24e638615` is HG6. SH0 Product head `fab07a65183915ecf5d131bc5f79a27a72bd4c78` has an empty diff [MEASURED]. `r1/heads`.
- `<local-path>` `2d69d7644e02346b761f21904fd73792af32a745` logs merge `4a8f7dfc4e1d059c9cbf4d5f6669a7860e21900b`. `21bdf90ba0982c5cefa3228a7aa8268da82a415e` on `6ac88f56a005c47b6c23c8d25b177ef54d6e1824` landed `tools/profile_shadow.py`, `tests/test_profile_shadow.py`, `tests/cases.json`. `docs/LOG.md:268`, `r1/writer.json` (`DELIVERED`), `r1/commits.txt`.

## 2. Decisions and deviations

LV kept profiles OFF. Tests replay overlay JSON and stage `MUTANTS` in `PrivateControl`. `r0/sources.md:487,526`, `tests/test_profile_shadow.py:408`.

## 3. Seams and hooks

- `compare(spec, capture, reports, plans, *, profiles=PASSIVE)` for H1/C1/V1/G1. `main(argv=None)` takes `record` JSON and `--profile`. Exit 0/1/2 [CITED] means pass/fail/input error. `tools/profile_shadow.py:391,571`.
- `run_canary(profile, spec, plans, *, drive=None, drain=None, read=None, trace=None, rejoin=None)` for S1/H0/H2/H3. Callbacks `drive(profile)`, `drain(deadline)`, `read()`, `trace()`, `rejoin()`. `CanaryInterrupted(reason, reports)` carries snapshots. Overlay needs `boundaries` and `drain_deadline_ms`. Missing callbacks give `AUSENTE — no inventar`, `pass=False`. `tools/profile_shadow.py:398,477,492`.
- Product `Report.shadow: Vec<Shadow>` uses `Shadow { index: u8, profile: Profile, would_settle: bool }`. `Report::record_shadow(&mut self, profile: Profile, evaluate: impl Fn(&StepTrace) -> Option<bool>)` deduplicates and omits unavailable votes. Replay shadow is empty. The finalizer records V1 alone. `src/run_executor.rs:62,69,77,89,312`.
- Join `standpoint.run.reply/v1`, plans and independent tail/press ledger by lineage, offer, `run_id`, `plan_digest`, ordinal, `proposal_id`, `actions[{index,input_id}]`, ACK, cutoff and custody. `shadow.v1` scores `EFFECT` as `confirmed`/`lost_yield` and `NO_EFFECT`/`REVERTED` as `false_settlement`/`clear` for positive/negative votes. `UNKNOWN` is `unjoined`, absent vote `withheld`. Default `UNPROVED` can confirm G1/C1. A positive vote on `REVERTED` fails. `tools/profile_shadow.py:78,128,152,240,370`.
- `passing_hops(blocks)` uses distinct hits, R03 `duplicate_input`, `foreign`, `invalid_run` and profile `false_settled`. R03 `countable` credits native `SETTLED`. `tools/profile_shadow.py:319,547`.

## 4. Tests

From `<local-path>` (`r1/writer.json`).

```sh
STANDPOINT_PRODUCT=../SH0-p STANDPOINT_DOCS_PRODUCT=../SH0-p PYTHONPATH=../SH0-p:.:tests taskset -c 0-11 python3 -B -m unittest -v test_profile_shadow test_case_roster test_run_scoreboard test_timing_driver
```

`test_profile_shadow` (`tests/cases.json:821–847`).

```text
PassiveTests
test_unproved_default_can_confirm_g1_or_
