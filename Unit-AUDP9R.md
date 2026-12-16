# Unit AUDP9R

**AUDP9R — fix the confirmed findings of the independent audits of P9R**

Integrated: round 2 · product ad4330b · lab c1d0032

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | sol-read | [[r0|Run-2026-12-16-AUDP9R-r0]] |
| 2026-12-16 | r1 | FIX | sol-read | [[r1|Run-2026-12-16-AUDP9R-r1]] |
| 2026-12-16 | r2 | KEEP | sol-read | [[r2|Run-2026-12-16-AUDP9R-r2]] |

## Handoff report (excerpt)

# DV-9 AUDP9R handoff

Round records are relative to `<campaign-path>`.

## 1. What landed

- P `<local-path>` at `ad4330bdd8ea47d320c752f2fef7dcc031feedc6`. Merge delta is `src/authority.rs:3649`, `:3869`, `:7385` (+19/−17 [MEASURED]). New or changed public types, functions, traits, schema IDs and errors are AUSENTE.
- L `<local-path>` at `c1d00328c6a7c2b3467e8a76abff0ad83172cb2a` records `accept` (`docs/LOG.md:222`). Parent `eda146020740918ca4c0a09f35abf7985ac18651` merges `tests/test_cdp.py`, `tests/test_program_targets.py`, `tests/cases.json`. Lab inherited `tests/rust-unit/src/authority.rs`. `r2/review.md`
- `DELIVERED=16e98890de4950ab23f8a55c64101ab5306e9f81,d4859aec1040942ed4e4347f994bf933c983486a`. Neon `KEEP`. `r2/writer.json`, `r2/commits.txt`, `r2/review.md`

## 2. Decisions and deviations

- Muse and GLM confirmed that P9R's 325 ms [CITED] `HOVER_BASELINE_PROBE` could credit delayed hover paint to an inert press. All delayed mutants falsely settled on r0 parent `fc5b3d6` on `bbc12bd`-equivalent code. Ordinary `standpoint_propose click_at` passes `None` and waits the full 450 ms [CITED] `RASTER_STABILITY` after `UngrabServer`, so the sampled late paints enter `pre_input_rgb` before dispatch. `r0/sources.md:218`, `r0/writer.json` · `P/src/authority.rs:7142`, `:7370`, `:8212`
- Both legacy IDs, `test_perf9_browser_qualified_hover_wakes_before_fixed_wait` and `test_perf9_program_qualified_hover_wakes_before_fixed_wait`, now assert native `settle_wait >= 440 ms` [TARGET] after page-clock failures under load. RUN3 restored the P9R roster entries. Neon approved the AUDP9R roster edit in r2. `r0/sources.md:298`, `r2/review.md:26` · `L/tests/test_cdp.py:872`, `L/tests/test_program_targets.py:1120`

## 3. Seams and hooks

- `StagedRasterClick::wait(&mut self, run: Option<RunHover<'a>>) -> Result<()>`. `RunHover<'a>` carries `window: &'a StepWindow<'a>`, `motion: Stamp`, `terminal: &'a HoverTerminal<'a>`. Terminal type `dyn Fn(Stamp, &StepWindow<'_>) -> Result<bool> + 'a`. `P/src/authority.rs:7145`, `:7370`
- R10's `x11::HoverQualification::arm(x: &'a X, witness: &'a Witness, pixel: (u16, u16), owned: impl Fn(u32) -> bool, pending: &'a mut Vec<Event>, window: &StepWindow<'_>) -> Result<Option<Self>>` is gated on Run, an in-region pixel and `unbound_raster_click`. Lab exercises the Run terminal. `P/src/x11.rs:1393` · `P/src/authority.rs:3649`, `:3862`, `:7416` · `L/tests/rust-unit/src/authority.rs:1867`
- `tools.lab.select_python(view, cases, requested=None)` uses the sorted case roster. `L/tools/lab.py:1062` · `L/tests/cases.json:232`, `:796`

## 4. Tests added

- `test_cdp.Perf9OwnedBrowser.test_audp9r_browser_delayed_css_fade_remains_unproved` covers `late-fade` (`background-color 40ms ease 400ms` [CITED]), `UNPROVED`. `L/tests/test_cdp.py:918`
- `test_cdp.Perf9OwnedBrowser.test_audp9r_browser_delayed_hover_paint_remains_unproved` covers Chrome `late380`, `UNPROVED`. `L
