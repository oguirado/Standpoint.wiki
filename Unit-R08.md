# Unit R08

**R08 — independent live AX reader (zbus) and scoped wake (+ AT-SPI liveness hook)**

Integrated: round 3 · product 9f05d80 · lab 91f8189

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | fable-api-tools | [[r0|Run-2026-12-16-R08-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | fable-api-tools | [[r1|Run-2026-12-16-R08-r1]] |
| 2026-12-16 | r2 | FIX | sol-read | [[r2|Run-2026-12-16-R08-r2]] |
| 2026-12-16 | r3 | KEEP | sol-read | [[r3|Run-2026-12-16-R08-r3]] |

## Handoff report (excerpt)

# R08 handoff

Round receipts under `<campaign-path>`.

## 1. What landed

- Product `9f05d80fbc985409dba9c61974e6a4db59e9809b` merged `271a2b2371f8819b3543f1542b926d80c365fb2d` (`src/atspi.rs`, new `src/run_ax.rs`).
- Lab `91f8189c3931af71582f8f536697ca6c155ee35f` logs merge `9c436cc13f5516cf5283c6d4b1dd226631886521` of `5b2a0b0e57d33b5c12326330db3bcf50a3486448` (`tests/rust-unit/src/atspi.rs`, `tests/gtk_fixture.py`). `docs/LOG.md:211`, `r3/commits.txt`.
- `atspi::run_ax` exports `Bounds = (i32,i32,i32,i32)`, `Scope`, `Target`, `Control`, `Walk`, `Effect::{State,Value}`, `Wake::{Probe,Event,Fallback}`, `Proof`, `Trace`, `Reader`, `Watch<'a>`. Schema IDs AUSENTE. `src/atspi.rs:67`, `src/run_ax.rs:48,120,136,155,198,305,320,327,337,902,1129`.
- Faults `ax_sender_mismatch`, `ax_bus_mismatch`, `ax_registry_mismatch`, `ax_app_changed`, `ax_ancestry_changed`, `ax_ambiguous_target`, `ax_target_missing`, `ax_target_changed`, `ax_focus_changed`, `ax_effect_unavailable`, `ax_value_unavailable`, `ax_liveness_order`, `event_order`, `ax_deadline`, reactor `deadline`. `src/run_ax.rs:50,415,1167,1183,1284`.

## 2. Decisions and deviations

Independent zbus pins socket and authenticated `GetId` across reconnects. Pipelined full walks charge identity, window and targeted ancestry, focus and display reproof. R12 owns V1 feedback in `src/authority.rs`. `r0/sources.md:414`, `src/run_ax.rs:423,623,765,987`, `r3/review.md:5`.

## 3. Dependent seams

- `Reader::new(socket: PathBuf, bus: (u32,u64), registry: (u32,u64), image: FileIdentity) -> Result<Self>` (PID/birth pairs). `read(&mut self, scope: &Scope, target: Option<&Target>, end: Instant) -> Result<Walk>`. `watch(&mut self, owner: &Owner, scope: Scope, target: Target, issued: Walk) -> Result<Watch<'_>>`. `src/run_ax.rs:915,987,1000`.
- `Target::from(&ClickTarget) -> Self`, `Control::latched(&self) -> u64`, `Walk::control` and `Walk::admit(&self, target: &Target) -> Result<&Control>`, `Walk::legacy(&self) -> Vec<(String,String,Bounds,u64)>`, `Reader::trace` and `Watch::trace(&self) -> Trace`. `src/run_ax.rs:143,167,209,227,243,941,1147`.
- `Watch: Source<Output=Proof> + AppLiveness`. `arm`, `drain`, `fence` each take `(&mut self, window: &StepWindow<'_>) -> Result<()>`. `probe(&mut self, baseline: &Watermark, window: &StepWindow<'_>) -> Result<Probe<Proof>>`. After dispatch call `round_trip(&mut self, last_press: Instant, window: &StepWindow<'_>) -> Result<()>`. Liveness uses app `GetState`. `src/run_reactor.rs:478,770`, `src/run_ax.rs:1032,1203,1283`.

## 4. Tests added

`atspi::run_ax_tests` (`tests/rust-unit/src/atspi.rs:188`, `docs/LOG.md:211`).

```text
r08_walk_equals_the_full_reader_and_charges_every_call_without_spawns
r08_calculator_walk_publishes_the_single_value_and_admits_only_keys
r08_forged_reply_sender_is_refused_and_the_transport_reauthenticates
r08_replaced_socket_is_refused_without_connecting_to_it
r08_socket_rebound_during_the_walk_refuses_the_completed_snapshot
r08_changed_bus_id_is_refu
