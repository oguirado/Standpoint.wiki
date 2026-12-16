# Unit AUDGR08

**AUDGR08 — fix the confirmed GLM test/Lab audit findings of R08 (Muse findings were fixed by AUDR08)**

Integrated: round 1 · product 705a271 · lab f5f6cf0

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-AUDGR08-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-AUDGR08-r1]] |

## Handoff report (excerpt)

# AUDGR08 handoff

`r0/`, `r1/` and `verify_r1/` are under `<campaign-path>`.

## What landed

- Product pin `705a2717601c92f081282d7a7465f7b3e4c85ff2` is ISS46. Its first parent `7ff2072cfeb387662ad8e074bcd3537cd64b134a` is the tested Product. AUDGR08 Product diff is empty. Public API, trait, schema ID and error changes are AUSENTE. (`r1/review.md:3`)
- ISS46 owns `contracts/control-v2.schema.json:530` (`dispatch_breakdown`), `standpoint/coordinator.py:1819`, `standpoint/mcp.py:580`, `standpoint/observation.py:380` and `standpoint/program.py:24`.
- Lab pin `f5f6cf00574e81246514a6ad61a1898ee2569f06` records `accept` for `2d7c4442cee558a771edf83a40562865dde5347a` of `ba10997fa0c2755eabd438f8030cfd85228ebd00`. Unit files are `tools/lab.py`, `tests/cases.json`, `tests/rust-unit/src/atspi.rs`, `tests/gtk_fixture.py`. (`docs/LOG.md:229`, `r1/commits.txt`, `r1/review.md:4`)

## Decisions and deviations

- M1 isolates the registered `src/atspi.rs` overlay from other failures and rosters `atspi::run_ax_tests::` and `atspi::program_connection_tests::`. (`tests/rust-unit/overlays.json:13`, `tests/cases.json:1140`, `tools/lab.py:816`)
- M2 covers R08/AUDR08 (`bb6fb68`) pre-press refusals `ax_ambiguous_window`, `ax_target_changed`, `ax_window_mismatch`, `ax_app_changed`. m4 covers registry, owner, node and text limits via `ax_tree_incomplete`, `ax_ambiguous_app`, `ax_owner_mismatch`. (`src/run_ax.rs:262`, `:671`, `:746`, `:944`, `src/atspi.rs:51`, `r0/review.md:63`)
- m3 scales budgets by walk time, requires a probe plus 2 completed fallback rereads, and preserves `300 ms <= took < 600 ms` [TARGET]. m5 checks `spawned == 0` and a fresh `GetId` reply after the dead press. Live `strace` covers transient spawns. m6 hashes the fixture before and after use. (`tests/rust-unit/src/atspi.rs:819`, `:1094`, `:1604`, `:2359`, `:2388`, `tests/gtk_fixture.py:216`, `:396`)

## Seams and hooks

- `qualify(product, lab, view, work, product_rev, lab_rev, report)` uses `qualify_r08(report, product, lab, view, work, product_rev, target, roster)` → `(rc, census)`, `private_overlays(view, lab, files, *, source=None)` and `require_rust_census(key, expected, discovered)`. Stages are `r08-private-overlay`, `r08-private-rust-build`, `r08-private-rust-listing`, `r08-private-rust`, `r08-live`. (`tools/lab.py:437`, `:488`, `:816`, `:872`)
- Lab supplies `R08_AX_FIXTURE` from the `standpoint_engine` build, `HOST_RUN`, `PYTHONPATH` and `product_rev`. In `r08_live-*/case.json`, `r08_ax` rows carry `fixture_sha256` and `product_revision`. (`tools/lab.py:828`, `:848`, `:862`, `tests/gtk_fixture.py:359`)

## Tests added and how to run

New `atspi::run_ax_tests::` cases (`tests/rust-unit/src/atspi.rs:1146`, `:1706`).

- `r08_refuses_a_calculator_value_changed_before_press`
- `r08_requires_one_live_window_with_the_observed_title_and_bounds`
- `r08_rejoins_the_window_after_the_targeted_walk_before_press`
- `r08_rejoins_the_application_after_the_window_before_press`
- `r08_refuses_a_ne
