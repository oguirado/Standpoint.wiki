# Unit AUDGX86C

**AUDGX86C — fix the confirmed GLM test/Lab audit findings of X86C (Muse audit: 1 minor only)**

Integrated: round 1 · product 37aa67c · lab 4cb0fce

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-AUDGX86C-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-AUDGX86C-r1]] |

## Handoff report (excerpt)

# AUDGX86C handoff

Round files under `<campaign-path>`.

## 1. What landed

- P `37aa67cb50da8a9659af12a7a78a90dbad8bbd4e`, `<local-path>`, changes `src/authority.rs:2729` and `src/cdp.rs:4584`. Wrong-point fault is `stale_geometry` / `stale_geometry_pre_hover_point`. (`P/src/cdp.rs:4709`)
- L `4cb0fcede028bf88786172237d8e7fd34b01c1af`, `<local-path>`, logs `accept` after merge `223fa42c3daddfce97b020d43a4c546eb4787247` adds `tests/rust-unit/src/cdp.rs`, `tests/rust-unit/src/x11.rs` and `tests/cases.json`. (`L/docs/LOG.md:230`)
- `DELIVERED=19166974984e5983942fea48f8d9e093c8afa61c,e8960145490650516132ded2ff16409d3ad1b84a` (P, L). New public APIs, types, traits, schema IDs and fault codes AUSENTE. (`r1/commits.txt`, `r1/writer.json:1`)

## 2. Decisions and deviations

- M1 repeat binding clicks step off and back via checked XTEST inside the field, clear of popups. Trusted binding moves reset frame sampling. (`P/src/authority.rs:6587`, `P/src/cdp.rs:4584`)
- M2's `ClickPipe` withholds selected Chrome ACKs. Recognized pre-press `cdp_read_failed` yields `REFUSED` / `not_sent` / `dispatch_count=0` [CITED]. (`L/tests/rust-unit/src/cdp.rs:3287`, `P/standpoint/coordinator.py:973`, `:2387`)

## 3. Seams and hooks

- `Binding::browser_input(&mut self, id: &str, input: BrowserInput) -> Result<Output>` calls `hover_browser_field(x: &X, w: &Witness, field: &BrowserField) -> Result<x11::HoverMotion>`. (`P/src/authority.rs:2613`, `:6587`)
- `ProfilePort::hover_control(&mut self, doc: &OwnedDocument, w: &x11::Witness, control: &BrowserField, motion: impl FnOnce() -> Result<x11::HoverMotion>) -> Result<()>` runs `ProfilePort::begin_hover` and `finish_hover`. (`P/src/cdp.rs:4524`)
- `x11::owned_hover_motion(x: &X, w: &Witness, center: [i64; 2], authority_live: impl FnOnce() -> Result<()>) -> Result<HoverMotion>`. (`P/src/x11.rs:1632`)
- `#[cfg(test)] pub(crate)` `Service::browser_fixture<T>(&self, id: &str, work: impl FnOnce(&mut ProfilePort) -> T) -> Result<(T, bool, bool)>` returns (result, uncertain, has grant) for the session ID. Route `Operation::BrowserInput { session, frame, input: BrowserInput::Click { target } }` through `Service::request`. (`P/src/authority.rs:5177`, `L/tests/rust-unit/src/cdp.rs:3443`)

## 4. Tests added and rerun

`cdp.rs` and `x11.rs` below are in `L/tests/rust-unit/src/`.

| Test ID | Assertion |
|---|---|
| `cdp::transport_tests::audgx86c_bad_hover_promise_cannot_request_motion` | `stale_browser_target_pre_hover_arm` before motion. `cdp.rs:3173` |
| `cdp::transport_tests::audgx86c_binding_hover_ack_loss_keeps_delivery_known` | `cdp_read_failed_pre_hover_mouse_move_ack_timeout` prefix, uncertainty false. `cdp.rs:3518` |
| `cdp::transport_tests::audgx86c_binding_hover_refuses_wrong_point_before_timeout` | `stale_geometry` / `stale_geometry_pre_hover_point`. `cdp.rs:3201` |
| `cdp::transport_tests::audgx86c_binding_press_ack_loss_fences_
