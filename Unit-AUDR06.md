# Unit AUDR06

**AUDR06 — fix the confirmed findings of the independent audits of R06**

Integrated: round 5 · product 7ff2072 · lab f689f17

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | sol-read | [[r0|Run-2026-12-16-AUDR06-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | sol-read | [[r1|Run-2026-12-16-AUDR06-r1]] |
| 2026-12-16 | r2 | NOCOMMIT | sol-read | [[r2|Run-2026-12-16-AUDR06-r2]] |
| 2026-12-16 | r3 | NOCOMMIT | sol-read | [[r3|Run-2026-12-16-AUDR06-r3]] |
| 2026-12-16 | r4 | FIX | glm | [[r4|Run-2026-12-16-AUDR06-r4]] |
| 2026-12-16 | r5 | FIX | glm | [[r5|Run-2026-12-16-AUDR06-r5]] |

## Handoff report (excerpt)

# AUDR06 handoff

Coordinates use the pins below. `<local-path>` contains `int-p`, `int-l`, `AUDR06-p`, `AUDR06-l`. Records are under `<campaign-path>`.

## 1. What landed

- P `sp/dv9-int` `7ff2072cfeb387662ad8e074bcd3537cd64b134a` changes `src/x11.rs` (+242/-73 [MEASURED]). Writer `sp/dv9-AUDR06-p` `a32eab8ea73d908af5640fa1c8c1e04f0805fe70`, parent `61cf353`.
- L `sp/dv9-lab` `f689f175250a47bc6fe8514a7b92a875905717f3` changes `tests/rust-unit/src/x11.rs` (+1279/-114 [MEASURED]). Writer `sp/dv9-AUDR06-l` `d4d75252cfb7969461e80e1b44c0c901936bac4a`, parent `8a6dfbb`. `r5/heads`, `r5/parents`, `r5/commits.txt`.
- Neon `FIX`, AUDR06 hunks `KEEP`, `r5/LV_OVERRIDE` = `KEEP (LV: only item inherited wheelinv)`, `r5/PARADA.txt` = `LIBRE`. Public signature and schema ID changes are AUSENTE. `r5/VERDICT`, `r5/review.md:29`.

## 2. Decisions and deviations

- `HoverQualification::validate_hit` and `drain` repeat after matching RGB and terminal proof. Post-capture own Damage, including reverted off-point paint, retains dwell. The veto adds `CirculateNotify`, `CreateNotify` and `GravityNotify`. P `src/x11.rs:1452`, `:1468`, `:1509`.
- `ping_timestamp` caps create/sample. `remove_marker` uses the cleanup reserve. `PingRecord::enable` tracks sent enable, and `abandon` preserves the primary fault. `PingRecord::control(&self, x: &X, request: u8) -> Result<()>` uses `cleanup_room()` to refuse `deadline` before `DisableContext`/`FreeContext` I/O. Disconnect reclaims what remains. P `src/x11.rs:2249`, `:2253`, `:2336`, `:2427`, `:2463`.
- GLM M1/M2 and m1-m4 covered `stale_probe`, `already_dispatched`, pointer `stale_geometry`, map/focus vetoes, both Damage axes, `ping_unavailable`, future-press `ping_unproved`, remembered stamp, tooltip ordering and quiet-PING budgets. `r0/sources.md:238`, `r5/sources.md:83`, `r4/review.md:27`.

## 3. Seams and hooks

- `HoverQualification<'a>::arm(x: &'a X, witness: &'a Witness, pixel: (u16, u16), owned: impl Fn(u32) -> bool, pending: &'a mut Vec<Event>, window: &StepWindow<'_>) -> Result<Option<Self>>`. `move_pointer(&mut self, stamp: Stamp, window: &StepWindow<'_>) -> Result<Instant>`, `take_pending(&mut self) -> Vec<Event>`, `baseline_matches(&self, window: &StepWindow<'_>) -> Result<bool>`. P `src/x11.rs:1393`, `:1427`, `:1438`, `:1443`.
- `HoverQualifier::qualify_hover(&mut self, terminal: &Self::Target, motion: Stamp, window: &StepWindow<'_>) -> Result<bool>`, with `Target = dyn Fn(Stamp, &StepWindow<'_>) -> Result<bool> + 'a`. `Ok(false)` keeps dwell. Replay pending even on error. Arm/move under grab, qualify ungrabbed, recheck hit, pointer, full baseline and crop under final grab. P `src/x11.rs:1374`, `:1504`, `src/authority.rs:3752`, `:3872`, `:7429`.
- `WmPing<'a, F>::new(x: &'a X, witness: &'a Witness, connect: F) -> Self`, `F: FnMut() -> Result<X>` for `AppLiveness::round_trip(&mut self, last_press: Instant, window: &StepWindow<'_>) -> Result<()>`. Reuse per receiver for `last_stamp
