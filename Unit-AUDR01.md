# Unit AUDR01

**AUDR01 — fix the confirmed findings of the independent audits of R01**

Integrated: round 0 · product 94ea24f · lab 93cd61f

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | astra-persistent | [[r0|Run-2026-12-16-AUDR01-r0]] |

## Handoff report (excerpt)

# AUDR01 handoff

## 1. What landed

- Product `<local-path>` at `94ea24fb7f461b4e4a6ac327954ccf89c83462c6` merges `e2cf1b5e76b5c5ac7230cc5cea7b1ded431fe5ee`. P = `src/run_protocol.rs`, S = `contracts/standpoint-run-v1.schema.json`.
- Lab `<local-path>` at `93cd61fcb8d16fac3bb9aba05f60f7f4527d2828` logs `accept` (`docs/LOG.md:182`). Its parent merges `34074ad25633f5a80d2d88defc82c762889045a3` (§4 tests). Round evidence in `<campaign-path>`.
- `Observation<'a>.capabilities: &'a Capabilities` supplies `min_room_ms: BTreeMap<Route, u32>` and `evidence_policy: String`. `Claim` adds private policy and step metadata. `Receipt.custody: Custody` uses `Released`/`Fenced` (wire `released`/`fenced`). P:85,92,580,688,722.
- Wire IDs `standpoint.run.req/v1`, `standpoint.run.reply/v1`. `$id` and new public traits — AUSENTE. Changed `$defs.Receipt`/`$defs.Reply`. New `#/$defs/VerifiedReceipts`. S:27,61,303,370,378.
- Faults include `invalid_timeout`, `unsupported` (missing route minimum), `deadline`, `wrong_binding` (empty), `unknown_run` (foreign/missing rejoin), `invalid_receipt`, `invalid_dispatch`, `invalid_reply`, `receipt_mismatch`, `invalid_continuation`, `invalid_prefix`, `invalid_stop_index`. P:422,482,617,624,728,772,871.

## 2. Decisions and deviations

Muse M1/M2 bind proof to `Claim`. m1–m3 define owner duties. GLM F1–F6 add tests. Shared F3 fixtures pass code-point/per-axis bounds and hit Rust `text_too_large` (>1024 UTF-8 bytes) or `invalid_scroll_delta` (`|dx|+|dy|>16`) [CITED]. P:405,607. S:136,150. `sources.md:211`, `review.md`.

## 3. Seams for R05/R12

- `admit(bytes: &[u8], binding: &str, existing: Option<&Claim>, live: Option<&Observation<'_>>) -> Result<Admission>`. Serialize lookup and durable insert by `(binding, run_id)` or insert atomically and re-admit the loser. Only the winning `Admission::Execute { request, claim }` may spend the observation. `Admission::Rejoin(Claim)` reads the prefix. Changed replay gives `run_body_changed`. P:598,607,628,655.
- `Step::action_digest(&self) -> Result<String>` hashes `[action,target,precondition]`. `Step::expectation_digest(&self) -> Result<String>` hashes `[expect,wait_until]`. Use compact UTF-8 JSON, declared field order and nulls for missing tuple entries. P:369,380.
- `Reply::decode(bytes: &[u8], claim: &Claim) -> Result<Self>` and `Reply::encode(&self, claim: &Claim) -> Result<Vec<u8>>` use the original claim, including rejoin. P:945,953.

## 4. Tests added

`tests/rust-unit/src/run_protocol.rs` (`run_protocol::run_protocol_tests`)

```
native_byte_and_scroll_limits
step_cannot_outlive_the_plan
input_needs_room_in_both_deadlines
room_uses_the_effective_route_of_each_input
unknown_delivery_cannot_release_custody
settlement_needs_joint_progress_and_native_proof
successful_read_needs_evidence_or_wait_outcome
every_step_status_has_a_dispatch_contract
receipt_identity_and_acknowledgement_are_checked_independently
reply_r
