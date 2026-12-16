# Unit R02

**R02 — timing lineage and attribution for standpoint_run (Lab)**

Integrated: round 1 · product 42c827c · lab 1128d4a

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-R02-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-R02-r1]] |

## Handoff report (excerpt)

# R02 · Timing lineage and attribution

Round records are under `<campaign-path>`.

## 1. What landed

- Product `<local-path>` at `42c827c043069a3964bfc8f58a8683507a582f0b` includes TMP2 in `docs/RUNBOOK.md:7`, `src/environment.rs:1489`, `standpoint/cli.py:1837` and `standpoint/coordinator.py:735`. `<local-path>` had +0/−0 [MEASURED]. (`r1/writer.json`)
- Lab `<local-path>` at `1128d4a3eaa7531cb491d5bc41c3435e5945da2e` logs `accept` after merge `92f20fd`. `<local-path>` delivered `tools/timing_driver.py` and `tests/test_timing_driver.py`, +32/−3 in r1, +388/−45 from `9bbcf83` [MEASURED]. (`docs/LOG.md:175`, `r1/review.md`)
- `DELIVERED=e704c180002c8f9f33d247809649ad6a3bd4e56c,464b460de15c08ca058ee9bd66bb552ef5c465fe`. Lab parent `25a077ce3249a2e729ccd5e9ab8b757acbcd9790`. (`r1/commits.txt`, `r1/heads`, `r1/parents`)

## 2. Decisions and deviations

- Optional `--build-identity build-identity-<arch>.json` adds `release_build_identity` digest, arch and GNU build IDs from TIM2 filename keys or TIM3 `object`/`file`. (`r0/sources.md:165`, `tools/timing_driver.py:65`)
- `mines-click` rotates visual cells on fresh `gnome-mines --big` boards. `--compare-successor` pairs `default` (omit `successor_include`) then `empty` (`successor_include=[]`) in fresh sessions for `chrome-click` and `chrome-type`. Both type arms prime focus with an empty-successor click. (`tools/timing_driver.py:415,451`)

## 3. Seams and hooks

Product retains frozen `standpoint.timing/v1` and the `_tool_reply` / `_native_reply_spans` join. (`contracts/timing-v1.schema.json:3`, `standpoint/mcp.py:135,167`)

Lab lines in `tools/timing_driver.py`.

- `build_identity(receipt_path, release_path=None)` returns `(launcher, identity)` using `standpoint.install-receipt/v1`, `standpoint.native-release/v1` and optional `standpoint.build-identity/v1`. `validate_identity(identity)` checks `revision, wheel_sha256, native_sha256, install_receipt_sha256, runtime_manifest_sha256`. (:65, :131)
- `Driver(rpc, validator, identity)` methods include `call(operation, block, expected="OK", *, arm=None, **arguments)`, `open(block, launch, *, arm=None)`, `close(block, context, *, arm=None)`, `run(calls, block_prefix, *, revision=None, scenario=None, trials=1, compare_successor=False)`, `browser(block, scenario, trials, *, compare_successor)` and `semantic(block, arm, context, action, *, empty)`. (:312, :321, :347, :374, :379, :415, :439)
- `main(argv=None)` requires `--receipt --schema --output`. Options include `--build-identity --block --calls-per-block --scenario --trials --compare-successor`. TMP1 imports `REACTION_SEED` and `reaction_server()`, a wrapper around `fixture_server(page)` for `bench/fixtures/reaction/index.html`. (:214, :240, :497, `tests/test_bound_control.py:3799`)
- `validate_row(validator, row)` checks `tool, call_id, request_id, block, arm, status, tim
