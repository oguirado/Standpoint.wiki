# Unit R07

**R07 — CDP lifecycle, scoped field proof, fused identity reads (+ hover/liveness hooks, V1 on run)**

Integrated: round 1 · product 41b6e95 · lab 444f468

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-R07-r0]] |
| 2026-12-16 | r1 | KEEP | astra-persistent | [[r1|Run-2026-12-16-R07-r1]] |

## Handoff report (excerpt)

# R07 handoff

## 1. What landed

- P `<local-path>` `41b6e95dec84273eaa8b9cefbe37f1af439124fb` merged `bbaecd6662f4f5c984c5484de5f951d35c316e96` (`src/cdp.rs`). `r1/commits.txt`
- L `<local-path>` `444f46867f7db57347989aefc405af4508a3febb` logs `debd2a9e1e38b7bf5329778f2ff4e85cc0a69023` merging `1a71ab2ee410a9cb355dea4b47bbe8a36d9a767b` (`tests/rust-unit/src/cdp.rs`, `tests/test_browser_click.py`). `L/docs/LOG.md:197`
- `RunField<'a>` carries `document: &'a OwnedDocument`, `field: &'a BrowserField`, `frame_id: &'a str`, `sequence: u64`. New schema IDs AUSENTE. New fault codes `invalid_expectation_region`, `visible_effect_unproved`, `stale_probe`, `event_overflow`, `delivery_uncertain`. `P/src/cdp.rs:1935,2069,2148,2535,4255,5086`

Reports in [R07](<round-record>).

## 2. Decisions and deviations

`fused_field` joins a browser batch and isolated-world sample before/after input with exact `OwnedDocument` equality. Discovery and tab/frame changes use the full join. `owned_fields` requires exact row equality, preserving empty AX `value_len: null`. Ambiguity, truncation, clipping or policy changes force full projection or refusal. `P/src/cdp.rs:3302,3401,3874,4006,4470`

## 3. Seams and hooks

- `ProfilePort::run_edit(&mut self, surface: OwnedSurface<'_>, issued: RunField<'_>, input: &BrowserInput, window: &mut StepWindow<'_>, attempted: &mut bool) -> Result<Value>`. `OwnedSurface<'a> = (&'a crate::profile::Candidate, &'a x11::X, &'a x11::Witness)`. Caller retains grant, writer and `attempted` through settlement. V1 requires independent pixels and adds `visible_sha256`. ACKed input may return `kind: "unproved"` with `reason`. `P/src/cdp.rs:1933,1942,5000,5083,5121`
- `HoverQualifier::qualify_hover(&mut self, target: &BrowserField, motion: Stamp, window: &StepWindow<'_>) -> Result<bool>` consumes its trusted motion even on expiry. `AppLiveness::round_trip(&mut self, last_press: Instant, window: &StepWindow<'_>) -> Result<()>` checks a post-press `Runtime.evaluate` in the owned world. R05 impls on `ProfilePort`. `P/src/cdp.rs:2511,2532`

## 4. Tests

`cdp::transport_tests` (`L/tests/rust-unit/src/cdp.rs:722`)

- `r07_lifecycle_retries_within_the_original_cutoff`, `r07_rotated_document_cannot_start_a_field_read`, `r07_selection_uses_both_utf16_endpoints`, `r07_backoff_caps_and_resets`
- `r07_one_reader_matches_reordered_replies_and_rejects_foreign_or_duplicate_ids`, `r07_modal_interrupts_the_batch_and_late_replies_drain_once`, `r07_fused_identity_preserves_all_document_members_and_restores_focus`
- `r07_dispatch_requires_a_fresh_probe_and_both_button_acks`, `r07_chrome_b_and_b2_cdp_edits`, `r07_run_edit_joins_wire_delivery_semantics_and_independent_paint`
- `r07_live_scope_matches_full_membership_or_falls_back_before_press`, `r07_changed_submit_target_rechecks_the_focused_field_policy`, `r07_visible_feedback_requires_new_persistent_local_pixels`
- `r07_fused_field_samples_focus_befo
