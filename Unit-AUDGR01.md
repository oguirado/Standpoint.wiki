# Unit AUDGR01

**AUDGR01 — fix the confirmed GLM test/Lab audit findings of R01 (Muse Wonder findings were handled by AUDR01)**

Integrated: round 0 · product 8e0a44b · lab 19ddeca

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | astra-persistent | [[r0|Run-2026-12-16-AUDGR01-r0]] |

## Handoff report (excerpt)

# AUDGR01 handoff

Campaign `<local-path>`. `r0` refers to `<campaign-path>`. Worktrees `<local-path>` and `<local-path>`.

## 1. What landed

- `DELIVERED=94ea24fb7f461b4e4a6ac327954ccf89c83462c6,2fe9d2afe2caf41ae7940552e5f849dc0ed10b98`. Product base and Lab writer tip. Lab parent `93cd61fcb8d16fac3bb9aba05f60f7f4527d2828`. `r0/writer.json:1`, `r0/commits.txt:1`.
- Product tip `8e0a44b70949c899976dd6827cbded33249d415f` carries AUDTMP2 in `src/environment.rs` and `standpoint/coordinator.py`. Lab merge `cced28a06708e2b130e8f0e274fdb3d7cf8814e3` landed `tests/rust-unit/src/run_protocol.rs` and `tests/test_run_protocol_schema.py`. Lab tip `19ddeca2108ad7a1dc6d2f3b25562ee2b247a11a` added `docs/LOG.md:186` (`accept`).
- Public API, trait, schema and error deltas AUSENTE. Wire tags `standpoint.run.req/v1` and `standpoint.run.reply/v1`. Schema `$id` AUSENTE. `contracts/standpoint-run-v1.schema.json:27`, `:61`, `:378`.

## 2. Decisions and deviations

Parent Product refused the traces. Lab pinned F1 custody, F2 dispatch, F3 schema/native comparison, F4 `unsupported_target`/`unsupported_expectation`, F5 `outside_frame` and F6 `wrong_binding`. AUDR01 supplied the limit descriptions. `r0/sources.md:295`, `:316`, `contracts/standpoint-run-v1.schema.json:136`, `:150`.

## 3. Seams and hooks

- `run_protocol::admit(bytes: &[u8], binding: &str, existing: Option<&Claim>, live: Option<&Observation<'_>>) -> Result<Admission>` yields `Admission::Execute { request, claim }` or `Admission::Rejoin(Claim)`. Serialize or atomically claim `(binding, run_id)` before spending the observation. Rejoin is read-only. `src/lib.rs:12`, `src/run_protocol.rs:580`, `:611`.
- `Request::decode(bytes: &[u8]) -> Result<Self>` and `Receipt::decode(bytes: &[u8]) -> Result<Self>` pair with `encode(&self) -> Result<Vec<u8>>`. `Reply::decode(bytes: &[u8], claim: &Claim) -> Result<Self>` and `Reply::encode(&self, claim: &Claim) -> Result<Vec<u8>>` require that same claim. `src/run_protocol.rs:534`, `:572`, `:796`, `:802`, `:946`, `:953`.

## 4. Tests extended

Added case IDs AUSENTE. Rust `run_protocol::run_protocol_tests` gained assertions in `golden_execute_rejoin_and_body_identity`, `closed_wire_and_strict_integers`, `match_scroll_and_checked_frame_bounds`, `predicates_are_bound_to_the_observation`, `unknown_delivery_cannot_release_custody`, `settlement_needs_joint_progress_and_native_proof`, `successful_read_needs_evidence_or_wait_outcome`, `every_step_status_has_a_dispatch_contract`, `receipt_identity_and_acknowledgement_are_checked_independently`, `reply_rejects_an_invalid_prefix_or_continuation_by_reason`, `a_stop_has_one_failure_then_only_untouched_steps`, `completed_cannot_truncate_an_admitted_plan`, `stopped_and_cancelled_require_the_untouched_tail`, `receipts_bind_both_digests_and_the_kind_of_step`, `rejoin_checks_original_identity_even_for_a_
