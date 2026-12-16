# Unit P9R

**P9R — PERF9 early hover release can SETTLE an inert click under a multi-frame hover fade (false SETTLED, shipped in 0.0.14)**

Integrated: round 1 · product bbc12bd · lab 4d5d2cb

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-P9R-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-P9R-r1]] |

## Handoff report (excerpt)

# P9R handoff

## What landed

- Product `bbc12bdae8a36ddb87b964ca10eb5f701281d565` merges `f86f98794fdd1973671a6bbbb39c37f783cb7820` (`<local-path>`, `src/authority.rs`, `src/x11.rs`). [commits.txt].
- Lab `4d5d2cbc4040bfa28a4b293f708e7aef9436f0a2` adds `docs/LOG.md:178` above merge `b2ebc3b0bd82242a5d83b84a78d8a77583c68129` of `06807b4f4187655a0293cd0f6602c1369cbbe921` in `<local-path>`. Files `tests/test_cdp.py`, `tests/test_program_targets.py`, `tests/rust-unit/src/authority.rs`. [commits.txt], [review.md].
- Exported API, trait, schema ID and fault ID changes AUSENTE. Crate-visible `x11::HoverBaseline` uses private `DrawableImage` and `HoverImageLayout`. Capture reuses `visual_mismatch`, `stale_geometry`, `unsupported_layout`, `unsupported_visual`, `invalid_stride`. `src/x11.rs:779,812,861,871,885,904,919,928`.

## Decisions and deviations

XDamage wakes the wait. Probe at H + 325 ms [TARGET] to catch the 300 ms [TARGET] tooltip. Early press requires matching `proof.before_rgb` in `proof.region` and a fresh full-drawable `GetImage` match to pre-hover RGB under the second grab. A missing probe or mismatch waits to H + 450 ms [TARGET]. `src/authority.rs:3699,7035,7064,7094`, [brief].

PERF9 in `0.0.14` credited remaining hover fade paint to an inert press [CITED]. Inline CSS/canvas fixtures cover it. The additional Lab Rust edit asserts `Some(!hover_paints)`. `tests/test_cdp.py:695,750`, `tests/rust-unit/src/authority.rs:5075,5116`, [brief], [review.md].

## Seams and hooks

- `x11::HoverBaseline::capture(x: &X, w: &Witness) -> Result<Self>` and `matches(&self, x: &X, w: &Witness) -> bool`. `capture_rectangle` uses `capture_image` before `frame::normalize`. `same_rgb` checks layout, then raw bytes or masked active rows. `src/x11.rs:746,787,877,890,944,948`.
- `StagedRasterClick::start(x: &'a X, w: &Witness, point: (i16, i16), receiver: Option<x11::Hit>, hover_pixel: Option<(u16, u16)>, proof: &RasterProof) -> Result<Self>`, `wait(&mut self, x: &X, w: &Witness) -> Result<()>`, `baseline_matches(&self, x: &X, w: &Witness) -> bool`. `src/authority.rs:7051,7094,7124`.
- `HoverDamage::wait(&self, until: Instant, pending: &mut Vec<Event>) -> Result<bool>`. Test hooks `HOVER_DOCUMENT_CHECK: RefCell<Option<Box<dyn FnMut(bool) -> Result<()>>>>` and `HOVER_WAIT_RESULT: RefCell<Option<(Event, Result<()>)>>`. `src/x11.rs:1250`, `src/authority.rs:8413,8414`.

## Tests added and how to run

- Product `x11::tests::hover_baseline_compares_rgb_and_rejects_mismatched_images` via `cargo test --locked --lib hover_baseline`. `src/x11.rs:2368`, [test.log].
- `test_cdp.Perf9OwnedBrowser` adds `test_p9r_browser_painted_hover_waits_and_late_effect_settles`, `test_p9r_browser_inert_click_during_hover_fade_remains_unproved`, `test_p9r_browser_inert_click_during_canvas_fade_remains_unproved`. `test_perf9_browser_qualified_hover_wakes_before_fixed_wait` checks press and dwell < 400 ms [TARGET]. `tests/test_
