# Unit R03

**R03 — offered trials and independent scoreboard (Lab)**

Integrated: round 5 · product ecba49f · lab 8ced6a3

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | fable-api-tools | [[r0|Run-2026-12-16-R03-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | fable-api-tools | [[r1|Run-2026-12-16-R03-r1]] |
| 2026-12-16 | r2 | NOCOMMIT | fable-api-tools | [[r2|Run-2026-12-16-R03-r2]] |
| 2026-12-16 | r3 | NOCOMMIT | fable-api-tools | [[r3|Run-2026-12-16-R03-r3]] |
| 2026-12-16 | r4 | FIX | sol-read | [[r4|Run-2026-12-16-R03-r4]] |
| 2026-12-16 | r5 | KEEP | sol-read | [[r5|Run-2026-12-16-R03-r5]] |

## Handoff report (excerpt)

# R03 handoff

Reports under `<campaign-path>`.

## 1. What landed

Worktrees `<local-path>`.

- `int-p` `ecba49fcc0cf5335881cfb60beae1024edccdffb`, R03 +0/-0 [MEASURED]. WHL1 `install/linux/wheel_backend.py:67`. R01 `StepStatus`/`Receipt` `src/run_protocol.rs:667,696`. `standpoint.run.req/v1`/`standpoint.run.reply/v1` `contracts/standpoint-run-v1.schema.json:27,378`.
- `int-l` `8ced6a3708654968200bbecaf4f4de1001267a40` (`docs/LOG.md:210`) took `3895843a37803182c117d75f215410fa6be794f8` from `ddc9e98569a27ce33caeef5a86cd21fe24fe9831`. `bench/fixtures/reaction/index.html` SHA-256 `d7f26f91b4b1f6be9f29bc96354b73b76539b5d4ab1244673de0b9d37e8f96f2` [MEASURED]. `r5/commits.txt`

## 2. Decisions

Hidden offers start after double-rAF, end on hit/timeout. Disputed `SETTLED` needs its own in-window hit to avoid `false_settled`/`unwitnessed`. `foreign` covers owned in-block cross-trial hits including corners. `UNPROVED`/`DEVIATED`/`INPUT_UNCERTAIN` misses charge attempts and wall. `r0/sources.md:211`, `r5/review.md:17`

## 3. Hooks

Lab `bench/standpoint_run_scoreboard.py`

```
score(offer, trials, receipts, plans, start_ms, cutoff_ms, *, offered=None,
  lost_ms=None, stray=(), native=NATIVE, custody=CUSTODY, prefix_receipts=())  # 430
summary(blocks, floor=FLOOR, min_blocks=MIN_BLOCKS)  # 609
passing_hops(runs, min_runs=MIN_RUNS)  # 647
form_verified(before, after, expected, receipts, plans, cutoff_ms,
  native=NATIVE, custody=CUSTODY, *, expected_keys, prefix_receipts=())  # 722
mines_verified(board, clicks, plans, cutoff_ms, native=NATIVE, custody=CUSTODY,
  *, bindings, prefix_receipts=())  # 759
```

`offer` adds judge-only seed to `window.__offer`. Calls use `run_id,receipt,sent_ms,returned_ms[,trial]`. Join `(run_id,index)` to admitted digests and `prefix_receipts`, including reads. Credit needs timely `SETTLED`, one dispatch, ACK, native `verified`, `released` custody and oracle hit. B2 uses fill/submit `expected_keys` for one addition. Mines counts cascades once, verifies via `bindings[(generation, position, cell)]`. (252, 430, 722, 759.)

Rates, attempts/refusals/uncertainty, yield, mean/p50/p90/max/n. ≥10 full 60 s blocks, each rate and one-sided 95% lower bound ≥300 verified/min. `passing_hop`/`historical_hop` at 95%/90%, ≥20 complete 30-offer runs per rung at contiguous 1000/500/300/250/200/150/100 ms [TARGET]. (609, 647.)

## 4. Tests

In `R03-l` (Node, `jsonschema`).

```bash
STANDPOINT_PRODUCT=../R03-p taskset -c 0-11 python3 -IB -m unittest discover -s tests -p test_run_scoreboard.py -v
```

`tests/test_run_scoreboard.py` (also `test_timing_driver.py`).

```
Offers:
test_generator_matches_the_page_arithmetic
test_seeds_reproduce_the_hidden_offers
test_page_offers_the_seeded_trials_and_hides_the_seed
test_a_hit_before_the_deadline_ends_the_trial_once
test_a_click_at_or_after_the_deadline_is_a_miss
test_a_timer_that_runs_early_waits_for_the_deadline
test_stale_timers_and_early_input_leave_the_live_trial_alone

