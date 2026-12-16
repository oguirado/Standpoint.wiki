# Unit R12

**R12 — native step executor, receipts, overlapped-scheduler seam and Product shadow hooks**

Integrated: round 2 · product 7157a06 · lab 66492d7

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [r0](Run-2026-12-16-R12-r0) |
| 2026-12-16 | r1 | FIX | astra-persistent | [r1](Run-2026-12-16-R12-r1) |
| 2026-12-16 | r2 | KEEP | astra-persistent | [r2](Run-2026-12-16-R12-r2) |

## Handoff report (excerpt)

# R12 handoff

Round sources under `<campaign-path>`. Coordinates at landed SHAs.

## What landed

- Product `7157a064473df07d8fffe83a19b03bc6b7ea1774` exports `authority::run_executor` (`src/run_executor.rs`). `src/authority.rs:4`, `install/linux/wheel_backend.py:110`.
- Lab `66492d73428b091af650ac81479ca598a953a6b9` logs `accept` (`docs/LOG.md:265`). Merge `c77190b` brings `tests/rust-unit/src/authority.rs` and `tests/cases.json:1298,1675`.
- `DELIVERED=fed07e4c0cf3ba199ded6b176ff9c3d878846930,9839d7076e8ca6afa47ade18de1ab03443582d5e`. Neon `KEEP`. `r2/writer.json`, `r2/commits.txt`, `r2/review.md:57,59`.
- R01/AUDR01 `standpoint.run.req/v1`, `standpoint.run.reply/v1`, `#/$defs/Receipt`. All receipt keys required. Unknown dispatch is null. `contracts/standpoint-run-v1.schema.json:27,303,378`.

## Decisions and deviations

Serial R05 scheduling. V1 requires visible proof for input settlement. LV authorized bookkeeping. Zero new runtime dependencies [CITED]. r1 fixed pre-input read cancellation and hover motion. `r0/sources.md:818`, `r1/review.md:10,14,15`, `r2/review.md:54`.

## Seams and hooks

- `Service::run_job(&self, principal: &str, session: &str, budget: RequestBudget) -> RunJob`. `RunJob::owner(&self) -> Result<Owner>`. `RunJob::execute(&self, bytes: &[u8], published: Option<Published<'_>>, queued: impl FnOnce(Control)) -> Result<Report>`. Resident `Published<'a> { frame_id, observed, observation_end, provider_end, lease_end }`. `src/run_executor.rs:28,123,155,162`.
- `SerialScheduler<'a>` implements `SettlementScheduler<Output = Receipt>`. `run(&mut self, writer: &mut Writer, plan: &Plan, executor: &mut dyn StepExecutor<Output>) -> Result<Vec<Receipt>>`. `StepExecutor<Output = Receipt>::execute(&mut self, index: u8, step: &Step, window: &mut StepWindow<'_>) -> Result<Output>`. `src/run_executor.rs:322`, `src/run_reactor.rs:755,775`.
- `Report { reply, trace, journal, shadow }`, `StepTrace { index, route, input_ns, ack_ns, effect_ns, commit_ns, visible_sha256, frame_id, successor_id }`, `Profile::{H1,C1,V1,G1}`, `Shadow { index, profile, would_settle }`. `Report::record_shadow(&mut self, profile: Profile, evaluate: impl Fn(&StepTrace) -> Option<bool>)` records once per step/profile. Executor samples V1 after commit. `src/run_executor.rs:41,54,62,69,89,312`.

## Tests added

`authority::lab_private_tests`. `tests/cases.json:1298,1675`.

```text
r12_cdp_hover_ack_timeout_records_motion_without_a_press
r12_live_chrome_assert_rechecks_the_committed_edit_without_retyping
r12_live_chrome_key_and_navigation_prove_the_requested_transition
r12_live_chrome_pairs_rejoin_and_visible_feedback
r12_live_durable_prefix_and_untouched_tail_after_each_fault
r12_live_expiry_and_cancelled_queue_never_spend_the_publication
r12_live_gtk_editor_confirms_insert_and_key_in_application
r12_live_gtk_pairs_rejoin_and_visible_feedback
r12_live_read_interruption_preserves_prefix_and_stops_the_suffix
r12_live_region_assert_binds_the_original_browser_document
r12_l
