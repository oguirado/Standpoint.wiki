# Unit R10

**R10 — passive raster scheduling, hover integration and the raster comparator seam**

Integrated: round 1 · product a09f818 · lab aa33bc9

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-R10-r0]] |
| 2026-12-16 | r1 | KEEP | astra-persistent | [[r1|Run-2026-12-16-R10-r1]] |

## Handoff report (excerpt)

# R10 handoff

## 1. What landed

Product `5db2dd6845b360e5c0177e6140bc1488bad4c545` → `a09f818b1a98a12677d625ae146622d8e3e6a7ff` (`P/src/authority.rs`). Lab `c8c6134cbd6470f14385cb5ecaa7edda554cd94c` → merge `0636d5828d9e76e57a59bc5fc8bb022389c040d7` (`L/tests/rust-unit/src/authority.rs`) → `aa33bc9fd7b131f53696de85f8cb37d0f7350fcb` (`L/docs/LOG.md:213`, `accept`). [Receipt][done] · [Commits][commits]

New public type `RasterComparator<'a>`. Runtime deps +0 [MEASURED]. Schema ID changes AUSENTE. `invalid_raster_mask`, `invalid_extent` and pre-motion `deadline` are refusals. Cutoff returns `unproved` / `region_change_unproved`. `P/src/authority.rs:7515,7524,7751,7347,8928`.

## 2. Decisions and deviations

`RasterWake` adds DAMAGE and maturity wakes to 25 ms polling. `RasterDwell` requires G to start ≥450 ms after F's post-ACK validation, or ≥100 ms with a witnessed receiver outside visual Program clicks [MEASURED]. `P/src/authority.rs:7277,7667,7674,8519`.

P9R's 325 ms quiet-hover release could settle delayed paint [CITED]. Fallback starts post-ungrab and reuses its deadline on recheck. Short unprobed steps refuse before motion, preserving the grant. `P/src/authority.rs:3768,3943,3994,7322,7369`. [Brief][brief] · [Review][review]

## 3. Seams and hooks

- G1 gets `RasterComparator::masked(width: u16, height: u16, excluded: &'a [bool]) -> Result<Self>` and `same_pixels(self, width: usize, a: &[u8], b: &[u8]) -> bool`. A mask excludes up to half of R [MEASURED] in both evidence and stability. Private `changed(self, proof: &RasterProof, after: &[u8], gesture: &Gesture, caret: Option<CaretRegion>) -> bool` preserves the click-dot exception and visible-gap check. `P/src/authority.rs:7520,7542,7801`.
- `StagedRasterClick<'a>` implements `HoverQualifier` with `qualify_hover(&mut self, terminal: &Self::Target, motion: Stamp, window: &StepWindow<'_>) -> Result<bool>`. `Target = HoverTerminal<'a>` is `dyn Fn(Stamp, &StepWindow<'_>) -> Result<bool> + 'a`. `Visual::execute_visual` accepts `hover: Option<RunHover<'_>>`. `P/src/authority.rs:7144,7414,8235` · `P/src/run_reactor.rs:759`.
- Test hooks `RASTER_PROBE` (`FnMut(&str, Instant, Option<Instant>)`), `RASTER_WAKE` (`Cell<Option<Instant>>`), `AFTER_RASTER_HOVER` (`FnOnce()`). `P/src/authority.rs:3954,7644,8752,9015`.

## 4. Tests added

`authority::lab_private_tests`, `L/tests/rust-unit/src/authority.rs:1114` to `:2499`.

```text
r10_requires_complete_rgb_for_both_baselines_and_effect
r10_caret_cannot_hide_missing_or_substituted_pixels
r10_mask_excludes_evidence_and_only_its_own_stability_pixels
r10_maturity_requires_a_new_capture_started_after_validation
r10_late_paint_reversion_document_and_missing_sample_restart_dwell
r10_hit_is_only_a_wake_and_errors_replay_the_buffered_prefix
r10_paint_drained_during_publication_invalidates_the_probe
r10_crop_rejects_bad_stride_bounds_and_short_unseen_rows
r10_silent_hover_keeps_the_motion_deadline_and_honors_cancel
r10_clock_only_hint_reprobes_and_maturity_has_its_
