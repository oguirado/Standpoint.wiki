# Unit R06

**R06 — X wake source; hover-qualification and app-liveness hooks (X11)**

Integrated: round 4 · product 38b0ac5 · lab 50c4015

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-R06-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | sol-read | [[r1|Run-2026-12-16-R06-r1]] |
| 2026-12-16 | r2 | FIX | sol-read | [[r2|Run-2026-12-16-R06-r2]] |
| 2026-12-16 | r3 | NOCOMMIT | astra-persistent | [[r3|Run-2026-12-16-R06-r3]] |
| 2026-12-16 | r4 | KEEP | sol-read | [[r4|Run-2026-12-16-R06-r4]] |

## Handoff report (excerpt)

# DV-9 R06 · X11 handoff

## What landed

- `P` (`<local-path>`), `38b0ac5ba0aa4bff9bb3ac64d9bb47c2cbf0520c`, merges `src/x11.rs`.
- `L` (`<local-path>`), `5217e5daba95003202d015e314be1ad8584b01df`, merges `tests/rust-unit/src/x11.rs`. `50c401548bd4205eba6e63bbf320d5be0f48a53b` logs `accept`. `L/docs/LOG.md:200`.
- `DELIVERED=f8545393ef384f63fcba38ab9c4f96e0c3fbb391,daacbd5652936417eff736f3802ce10b2ecb506d` (P, L). Neon `KEEP`. `r4/writer.json`, `r4/commits.txt`, `r4/review.md:31`.

Round receipts under `<round-record>`.

Application schema IDs AUSENTE. Hover faults `already_dispatched`, `stale_probe`, `event_overflow`, `stale_geometry`, `stale_process`. PING faults `deadline`, `ping_unavailable`, `ping_unproved`, `display_peer_mismatch`, `target_mismatch`, `record_unavailable`, `invalid_input_record`. `P/src/x11.rs:1305,1423,1460,1495,1530,1934–2227`.

## Decisions and deviations

- PERF9 `HoverDamage` wakes on real scoped DAMAGE at or after the motion fence. P9R early release requires unchanged RGB, inert terminal proof, intact hit/pointer and a veto on further paint or interference. At overflow, Run refuses and legacy `HoverDamage::wait` returns `Ok(false)`. `r0/sources.md:479–488`, `P/src/x11.rs:1282–1350,1462–1523`.
- `_NET_WM_PING` pairs the `WM_PROTOCOLS` echo with separate RECORD/XRes attribution on existing `x11rb`. `WmPing::ping` reserves 10 ms [CITED] pre-I/O for cleanup. `XDeadline` restores `END`. `ping_timestamp` guards expiry. `ping_stamp_loop` budgets up to 1 ms [CITED] per sleep. `ping_marker_error` maps post-cutoff `TimedOut` to `ping_unproved`. `P/src/x11.rs:1904,2016–2340`.

## Seams and hooks

R05 traits `P/src/run_reactor.rs:759,770`. X11 implementations `P/src/x11.rs:1370–1523,1968–1994`.

```rust
// HoverQualification<'a>: HoverQualifier
pub fn arm(x: &'a X, witness: &'a Witness, pixel: (u16, u16), owned: impl Fn(u32) -> bool,
           pending: &'a mut Vec<Event>, window: &StepWindow<'_>) -> Result<Option<Self>>
pub fn move_pointer(&mut self, stamp: Stamp, window: &StepWindow<'_>) -> Result<Instant>
pub fn take_pending(&mut self) -> Vec<Event>
pub fn baseline_matches(&self, window: &StepWindow<'_>) -> Result<bool>
type Target = dyn Fn(Stamp, &StepWindow<'_>) -> Result<bool> + 'a;
fn qualify_hover(&mut self, terminal: &Self::Target, motion: Stamp, window: &StepWindow<'_>) -> Result<bool>

// WmPing<'a, F>: AppLiveness where F: FnMut() -> Result<X>
pub fn new(x: &'a X, witness: &'a Witness, connect: F) -> Self
fn round_trip(&mut self, last_press: Instant, window: &StepWindow<'_>) -> Result<()>
```

## Tests added

`x11::lab_private_tests` in `L/tests/rust-unit/src/x11.rs`.

- `r06_hover_overflow_preserves_order_and_refuses` (16)
- `r06_damage_requires_real_post_motion_event_for_hit_subscription` (119)
- `r06_hover_samples_scoped_damage_and_requires_inert_terminal` (212)
- `r06_late_tooltip_with_unknown_terminal_refuses_before_press` (359)
- `r06_foreig
