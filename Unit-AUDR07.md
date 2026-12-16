# Unit AUDR07

**AUDR07 — fix the confirmed findings of the independent audits of R07**

Integrated: round 1 · product b93292b · lab 9f673ec

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-AUDR07-r0]] |
| 2026-12-16 | r1 | KEEP | astra-persistent | [[r1|Run-2026-12-16-AUDR07-r1]] |

## Handoff report (excerpt)

# AUDR07 handoff

P `<local-path>` · L `<local-path>`. Round records live under `<campaign-path>` in `<campaign-path>`.

## 1. What landed

- P merge `b93292b3a1ef7b6a5036bf7331043a144dd48064` landed `src/cdp.rs` (+288/−48 [MEASURED]).
- L merge `5bd394809316d2fbad1e5a82f6aee3f21731cfb4` landed `tests/rust-unit/src/cdp.rs`. Receipt `9f673ec2629450e696c24171ccc27567f8e2b841` (`accept`). `L/docs/LOG.md:227`.
- Writer `DELIVERED=fe424c2f92ab99d8fe9b7680e9e4e427e007e2fe,58da57160d8373fe229080ddca497e6c98c85f37` (`oguirado`). `r1/writer.json`, `r1/commits.txt:1`, `r1/heads:1`.
- New public declarations and schema IDs AUSENTE. Private `EditTransport`, `PreparedEdit`, `Port::{click_params,drain_replies}`, `WATCH_PAINT` and `FeedbackRegion::{watch,check_paint,finish}`. `P/src/cdp.rs:1030,1358,2230,2425,2498`.

## 2. Decisions and deviations

Writer confirmed all 3 majors, with 7 parent failures and 9 candidate passes [CITED]. `r0/sources.md:241`, `r0/writer.json`.

- A nonblocking `write_vectored` enqueues press/release or `Input.insertText` under the Owner lock. ACKs drain unlocked so cancel and publish proceed. Full pipe refuses `cdp_send_failed`. Short write sets `attempted`, invalidates the pipe and fences `input_uncertain`. Expiry gives `child_deadline`. `P/src/cdp.rs:2246,2285,2304`, `P/src/run_reactor.rs:712`.
- `begin_hover` checks `prepare_input(Input::Browser)` before and after arming. `invalid_read_step`, `already_dispatched` and `stale_probe` refuse before motion. `P/src/cdp.rs:4535,4631,5435`, `P/src/run_reactor.rs:624`.
- `WATCH_PAINT` (`standpoint.owned.paint`) checks the crop including the focus margin in the isolated world. Animation refuses with `visible_effect_unproved` before delivery or returns `{"kind":"unproved","reason":"visible_effect_unproved"}` after ACK. `P/src/cdp.rs:2425,2520,5435,5477,5488`.

## 3. Seams for dependents

```rust
ProfilePort::run_edit(&mut self, surface: OwnedSurface<'_>, issued: RunField<'_>,
    input: &BrowserInput, window: &mut StepWindow<'_>, attempted: &mut bool) -> Result<Value>
```

`OwnedSurface<'a> = (&'a crate::profile::Candidate, &'a x11::X, &'a x11::Witness)`. `RunField<'a>` carries `document: &'a OwnedDocument`, `field: &'a BrowserField`, `frame_id: &'a str`, `sequence: u64`. Observe on that writer and pass the issued editable field with `BrowserInput::Click` or `Type`. Retain grant, writer and `attempted` through settlement. `unproved` means known delivery. `P/src/cdp.rs:1971,2147,4282,5361`, `P/src/run_reactor.rs:559`.

`StepWindow::dispatch<T>(&mut self, kind: Input, transport: impl InputTransport<T>) -> Result<T>` consumes the input. Check-only calls use `prepare_input(&mut self, kind: Input) -> Result<PendingInput<'_, 'writer>>`. `P/src/run_reactor.rs:645,652,660`.

## 4. Tests

Added under `cdp::transport_tests`. `L/tests/rust-unit/src/cdp.rs:1349,1390,2110`.

```
audr07_modal_retires_only_outstanding_button_
