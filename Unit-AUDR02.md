# Unit AUDR02

**AUDR02 — fix the confirmed findings of the independent audits of R02**

Integrated: round 0 · product bbc12bd · lab 3fab832

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | sol-read | [[r0|Run-2026-12-16-AUDR02-r0]] |

## Handoff report (excerpt)

# AUDR02 handoff

Round files are relative to `<campaign-path>`. Code coordinates use the pins below.

## 1. What landed

- Product `<local-path>` at `bbc12bdae8a36ddb87b964ca10eb5f701281d565` contains P9R hover changes. `src/authority.rs:7035`, `src/x11.rs:871`. `AUDR02-p` delivered `48bb07a896c6cb0ab30b398fddbf67f69184f387` with an empty diff. New product APIs, types, traits and schema IDs are AUSENTE. `review.md:3`.
- Lab `<local-path>` merged `AUDR02-l` commit `6ff01a2320a33396c113a3324cefc4aa717639f9` via `676a9b49f3332621eae8844d52985e9305df46b0`. Pin `3fab8327e4c22856ae8103427839a9b2816309ac` adds the acceptance log. Changed `tools/timing_driver.py` and `tests/test_timing_driver.py`. `commits.txt`, `review.md:4`, `docs/LOG.md:179`.
- Contract IDs are `standpoint.timing/v1`, `standpoint.install-receipt/v1`, `standpoint.native-release/v1`, `standpoint.build-identity/v1`. New refusals include `invalid install receipt file inventory`, `install receipt omits {name}`, `Chrome proposal successor must match its comparison arm` and `installed build identity changed during measurement`. `contracts/timing-v1.schema.json:3`, `tools/timing_driver.py:79,89,96,107,122,202,537`.

## 2. Decisions and deviations

Muse M1 binds `runtime/runtime-manifest.json` and hashes every `receipt.files` entry before launch and publication, including `app/bin/python`, installed `standpoint/mcp.py`, wheel, launcher and natives. Muse m1 makes `release_build_identity` mandatory and binds arch, object digests and `gnu_build_id`. `tools/timing_driver.py:69,104,109,120,156,535,549`.

Muse M2 assigns Chrome type focus clicks `arm="setup"` with `successor="empty"`. Visual `click_at` requires `dispatch_count == 1` and delivered status, no `observation`, and verified `program-region-change` with `region_changed`, the requested region and original frame, a distinct after-frame and distinct valid crop digests. `tools/timing_driver.py:195,240,393,418,482`.

## 3. Seams and hooks

- Supply `--receipt` (`install-receipt.json`), `--build-identity` (`build-identity-<arch>.json`), `--schema` (`contracts/timing-v1.schema.json`) and an unused `--output`. Use `--compare-successor` with `--scenario chrome-click` or `chrome-type` for fresh paired sessions. Set `--scenario mines-click` for visual runs. `tools/timing_driver.py:467,497,546`.
- `build_identity(receipt_path, release_path)` returns `(launcher, identity)`. `publish(output, rows, identity, validator_path, calls=None, *, receipt_path, release_path)` rechecks identity before linking JSONL and `.manifest.json` with input and output digests. `tools/timing_driver.py:69,135,506,524,535`.
- `Driver.call(self, operation, block, expected="OK", *, arm=None, before_frame=None, **arguments)` invokes `validate_proposal_result(block, arm, result, action, successor, before_frame)` before `validate_row(validator, row)`. `Driver.run` checks MCP `serverInfo.buildRevision` aga
