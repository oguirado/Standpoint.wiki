# Unit R01

**R01 — standpoint_run closed plan and receipt contract (schema + Rust types, no execution)**

Integrated: round 0 · product 7134339 · lab c5744d5

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | astra-read | [[r0|Run-2026-12-16-R01-r0]] |

## Handoff report (excerpt)

# R01 · standpoint_run

Worktrees `<local-path>`, reports `<campaign-path>`.

## 1. What landed

- `int-p` `7134339f0705941ddcfa820340d1a3c736c64bb4` merged `84b51ad103d33cd77863e54319804deb6d0d567f` (base `73e591eed3417ab5606cfc1e0ad4e528ce982694`). `src/run_protocol.rs`, `src/lib.rs:12`. (`commits.txt:1`)
- `int-l` `c5744d5731742ac98707898d30f18e26a673c5c2` logged merge `eadf33c6ee4fd676f799676bbc4f88fb5deb284c` of `4ce919ddc95ed3de6dbb53afad00432ed2df0c7b` (base `295c9fa16beaf3809e67719b7ebf334de2dffbd1`). `tests/rust-unit/overlays.json:68`, `tests/rust-unit/src/run_protocol.rs:2`, `tests/test_run_protocol_schema.py:26`, `docs/LOG.md:173`.
- `standpoint.run.req/v1`, `standpoint.run.reply/v1`, `#/$defs/Receipt`. Schema `$id` and public traits AUSENTE — no inventar. (`contracts/standpoint-run-v1.schema.json:27,303,359`)

| Public types | `src/run_protocol.rs` |
|---|---|
| Route, Capabilities, Observation, Rect, Point, Reference, Anchor, Relation, Locator | 76,84,91,102,126,133,139,146,165 |
| Action, Expect, PropertyValue, Predicate, Step, RequestSchema, Return, Plan, Request, Claim, Admission | 233,246,255,262,328,464,471,484,497,552,559 |
| StepStatus, Receipt, ReplySchema, RunStatus, Timing, Reply | 615,636,723,730,743,763 |

Faults `duplicate_key, unknown_field, unsupported_tag, invalid_integer, invalid_request, invalid_utf8, outside_frame, invalid_match, invalid_relation, invalid_anchor, unissued_region, invalid_property, invalid_event, invalid_timeout, invalid_read_step, invalid_input_step, text_too_large, invalid_text, invalid_keysym, invalid_scroll_delta, unsupported_target, unsupported_expectation, request_too_large, skill_with_steps, unsupported, invalid_identifier, invalid_context, invalid_policy, invalid_step_count, wrong_binding, unknown_run, run_body_changed, invalid_receipt, invalid_dispatch, receipt_too_large, invalid_reply, invalid_continuation, receipt_mismatch, invalid_prefix, invalid_stop_index, reply_too_large`. (`src/run_protocol.rs:19,109,185,284,368,506,570,667,784`)

## 2. Decisions

`execute` pins live `context`/`evidence_policy`. Canonical bytes elide `return=token` and O1 `independent=false`. Reserved `skill` (R19), `chain` (R20), `settlement`, `max_in_flight` yield `unsupported`. `skill_with_steps` enforces exclusivity. `fail_fast`, client `plan_sha256`/`plan_digest`, `expect` digests are rejected. (`sources.md:177`, `src/run_protocol.rs:368,506,570`)

## 3. Seams

- `admit(bytes: &[u8], binding: &str, existing: Option<&Claim>, live: Option<&Observation<'_>>) -> Result<Admission>`. `Admission::Execute { request, claim }` carries `Claim { binding, run_id, plan_digest }` scoped to principal/incarnation/session. ID-only `rejoin` or same-digest `execute` yields `Admission::Rejoin(Claim)`. Changed body yields `run_body_changed`. (`src/run_protocol.rs:497,549,570`)
- `Request`, `Receipt`, `Reply` expose `decode(bytes: &[u8]) -> Result<Self>` and `encode(&self) -> Result<Vec<u8>>`. `Step
