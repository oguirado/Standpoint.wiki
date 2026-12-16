# Unit PG1

**PG1 — animated raster mask and passive shadow verdict**

Integrated: round 1 · product 7f7fca5 · lab 53935ef

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [r0](Run-2026-12-16-PG1-r0) |
| 2026-12-16 | r1 | FIX | astra-persistent | [r1](Run-2026-12-16-PG1-r1) |

## Handoff report (excerpt)

# PG1 handoff

P = `<local-path>`. L = `<local-path>`. Code lines use landed revisions. `U` = `<campaign-path>`, `R` = `U/r1`.

## 1. What landed

- P `7f7fca53d6f18e09a8563b2b50955409b320a6f3` from `8f1c06c980d1b5afb52f172ccb64e57299e9770d`. `P/src/authority.rs`, `P/src/run_executor.rs`.
- L `53935efadd47172755ed627423ddacc8ff1b4eff` from `aaaf52139ee366615885914c496665f102ad45cf`. `L/tests/rust-unit/src/authority.rs`, `L/tests/cases.json`. “LV: inherited-only review”. Receipt `r1 19:16:26` [CITED]. `<campaign-path>`, `R/commits.txt:1,27`.
- `Profile::G1` now emits passive `Report.shadow` rows. Public type, function, trait, schema ID and error changes are AUSENTE. `P/src/run_executor.rs:53,343`.

## 2. Decisions and departures

Train box R on three consecutive independent pre-input X11 publications in one generation. Keep two displaced RGB planes, span ≥450 ms and mask ≤50% [MEASURED]. Rejoin the frozen mask to input. `P/src/authority.rs:8108,8233,8275,8405`.

G1 stays off for release settlement. Without native J, release withholds the row. Only Lab adds independent J for pure Program raster. A Lab `UNPROVED` row requires `region_change_unproved` and no `wait_until`. LV deferred enable thresholds. `U/r0/sources.md:377,378`, `P/src/authority.rs:8596`, `P/src/run_executor.rs:752`.

## 3. Seams and hooks

- `Report::record_shadow(&mut self, profile: Profile, evaluate: impl Fn(&StepTrace) -> Option<bool>)` deduplicates per ordinal/profile. `RasterObservation::evaluate(&self, step: &StepTrace) -> Option<bool>` requires terminal sync and a trace join. `None` withholds the row. `Some(false)` records a negative vote. `P/src/run_executor.rs:77,114,343`.
- `RasterTrial::arm(mask: RasterMask, b: &Binding, p: &Proposal) -> Option<Box<Self>>` binds input. `RasterTrial::successor(self, b: &Binding) -> Option<RasterObservation>` joins J after `Grounding::execute_visual`. `P/src/authority.rs:8405,8546`, `P/src/run_grounding.rs:1095`.
- `tests::RASTER_FINAL` takes `FnOnce(&Binding) -> Option<(Frame, Vec<u8>)>` and `RASTER_JOIN` takes `FnOnce(&RasterTrial, &Frame, Instant)`, boxed in `RefCell<Option<_>>`. `RASTER_LEARNED: Cell<Option<(usize, u64)>>` reports excluded pixels and learning ns. `RASTER_EVAL_NS: Cell<u64>` reports evaluation ns. `P/src/authority.rs:10167`.

## 4. Tests added

With authority/effect overlays in scratch and Xvfb, run `cargo test --locked --lib authority::lab_private_tests::pg1_ -- --nocapture --test-threads=1`. See `checks.committed-pair` in the commands receipt. Prefix IDs with `authority::lab_private_tests::`. `L/tools/lab.py:437`, `L/tests/rust-unit/overlays.json:18,53`, `L/tests/cases.json:1326`.

```text
pg1_damage_must_have_a_known_drawable_and_complete_rectangle
pg1_history_does_not_cross_receiver_or_document_changes
pg1_interrupted_frames_only_veto_stability
pg1_join_requires_ack_both_baselines_validated_dwell_and_later_full_j
pg1_live_cutoff_without_inde
