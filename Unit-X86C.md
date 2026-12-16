# Unit X86C

**X86C — x86_64 hosted smoke: browser click returns INPUT_UNCERTAIN with page_clicks 0 (regression 0.0.13 → 0.0.14)**

Integrated: round 7 · product fc5b3d6 · lab c84d9b8

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-X86C-r0]] |
| 2026-12-16 | r1 | FIX | sol-read | [[r1|Run-2026-12-16-X86C-r1]] |
| 2026-12-16 | r2 | FIX | sol-read | [[r2|Run-2026-12-16-X86C-r2]] |
| 2026-12-16 | r3 | FIX | sol-read | [[r3|Run-2026-12-16-X86C-r3]] |
| 2026-12-16 | r4 | FIX | sol-read | [[r4|Run-2026-12-16-X86C-r4]] |
| 2026-12-16 | r5 | KEEP | sol-read | [[r5|Run-2026-12-16-X86C-r5]] |
| 2026-12-16 | r6 | FIX | sol-read | [[r6|Run-2026-12-16-X86C-r6]] |
| 2026-12-16 | r7 | KEEP | sol-read | [[r7|Run-2026-12-16-X86C-r7]] |

## Handoff report (excerpt)

# X86C handoff

`U` = `<campaign-path>`, `E` = `<campaign-path>` under `<campaign-path>`. Lines use landed commits.

## 1. What landed

- Product `int-p` `fc5b3d6106418946e5c590ec5aae16d45429524b` merges `4c0d664c19b92509dedb167858037c8e3b6e3cf4`. `.github/standpoint_smoke.py`, `src/authority.rs`, `src/cdp.rs`, `src/x11.rs`, `standpoint/coordinator.py`.
- Lab `int-l` `c84d9b8232f45c5336dae27e3a1c248d29dd52a7` (`accept`, `docs/LOG.md:212`) follows merge `d6b02ddf68f43e1a0d6478527b638fd8892cac4c` of `0e6762d6954d4060e9da745fb873e384445d5b46`. `tests/cases.json`, `tests/rust-unit/src/authority.rs`, `tests/rust-unit/src/cdp.rs`, `tests/test_browser_click.py`. `U/r7/commits.txt`.
- New operations, trait signatures and schema IDs AUSENTE. `standpoint_propose` click `delivery.reason` uses `Settlement.browser_click_diagnostic: str | None = None` or `BrowserActionRefused(code, *, reason=None, delivery_reason=None)`. `standpoint/coordinator.py:471,575,1480,2335`.

## 2. Decisions and deviations

[MEASURED] Run `49704093197` hit `cdp_read_failed_pre_hover_mouse_move_ack_timeout_t1993_b1992` (`page_clicks=0`, `events=[]`). Checked X11 motion bypasses the cold `Input.dispatchMouseEvent(mouseMoved)` ACK. Button RPCs retain existing caps. `E/diag-run-49704093197/standpoint-smoke-diagnostics/summary.json`, `src/authority.rs:2720`.

Fixture reproduced the stall. First bad revision and Chrome trigger AUSENTE. `U/r0/sources.md:157`, `U/r5/review.md:21`.

## 3. Seams and hooks

- `x11::owned_hover_motion(x: &X, w: &Witness, center: [i64; 2], authority_live: impl FnOnce() -> Result<()>) -> Result<HoverMotion>` proves routing, idle inputs, custody and root landing (`HoverMotion::X11`). `HoverMotion::Cdp` at target or without XTEST. `src/x11.rs:1594`.
- `ProfilePort::hover_control(&mut self, doc: &OwnedDocument, w: &x11::Witness, control: &BrowserField, motion: impl FnOnce() -> Result<x11::HoverMotion>) -> Result<()>`. `HoverQualifier::qualify_hover(&mut self, target: &BrowserField, motion: Stamp, window: &StepWindow<'_>) -> Result<bool>` consumes R07 motion. `src/cdp.rs:4282,2713`.
- `ProfilePort::finish_hover(&mut self, target: &BrowserField, motion: Stamp, window: Option<&StepWindow<'_>>) -> Result<()>`. Owned click passes `None`. `src/cdp.rs:4289,4423`.
- [MEASURED] `OwnedBrowser.execute(self, observation, decision, images, cancellation, tab_command=None)` maps trusted pre-press `cdp_read_failed` ACK timeout/IO/EOF to unfenced `REFUSED/not_sent/0`. Stale proof gives `STALE_FRAME/not_sent/0`. Unproved delivery (`delivery_uncertain` for attempted faults) fences as `INPUT_UNCERTAIN/unknown/null`. Missing effect can give `UNPROVED/delivered/1`. `standpoint/coordinator.py:598,926,958,1480,2133,2335,2375`.

## 4. Tests

- `cargo test --locked --workspace -- x86c` covers `x86c_only_an_attempted_click_fault_revokes_with_click_provenance` (`src/authority.rs:9239`) and `x86c_hover_without_move_ack`, `x86c_prepress_batch_read_timeout_keeps_provenance`, `x86c_
