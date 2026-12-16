# Unit AUDGR02

**AUDGR02 — fix the confirmed GLM test/Lab audit findings of R02 (Muse Wonder findings were handled by AUDR02)**

Integrated: round 0 · product e5414ba · lab d476e59

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | sol-read | [[r0|Run-2026-12-16-AUDGR02-r0]] |

## Handoff report (excerpt)

# AUDGR02 handoff

`r0/` resolves to `<campaign-path>` under `<local-path>`.

## 1. What landed

`DELIVERED=bbc12bdae8a36ddb87b964ca10eb5f701281d565,cf339fe56fbb1305a38d4343bf3cb4d7a7012a55`. `r0/heads:1`, `r0/writer.json:1`.

- Product `<local-path>` reused `Integrate DV-9 P9R (round 1)`. Pin `e5414bad65bd9e7713d9e1c5e671aa8aa6bad1fd` belongs to `Integrate DV-9 CL5RUN (round 2)` (`MAP.md:24`, `README.md:81`, `docs/AGENT_INSTALL.md:157`, `standpoint/cli.py:2029` for `RunRetired(WireError)` / `RUN_RETIRED`). AUDGR02 public type, function, trait, schema and error changes are AUSENTE. `r0/parents:1`, `r0/review.md:3`.
- Lab `<local-path>` merged `Cover audited timing driver contracts` from base `3fab8327e4c22856ae8103427839a9b2816309ac` via `55a6a39826a9361f98f361bcdcc1f30774517b93`. The merge changed `tests/test_timing_driver.py`. Pin `d476e5968478ee7792573b60d9c8ad760e8a0bbc` added `accept` in `docs/LOG.md:181`. Lab lines below use that pin. `r0/commits.txt:1`, `r0/review.md:4`.

## 2. Decisions and deviations

GLM M1–M4 and m1–m2 exposed coverage gaps. AUDR02 handled Muse Wonder. The driver blob matches the parent. Targeted mutants supply the red contrast. Fake RPC exercises real calls and PNG fixtures exercise target selection. The guard cases assert `ValueError`. `r0/sources.md:279,293,300`, `r0/writer.json:1`, `r0/review.md:13–19`.

## 3. Seams and hooks

- `Driver(rpc, validator, identity)` exposes `run(self, calls, block_prefix, *, revision=None, scenario=None, trials=1, compare_successor=False)` and `call(self, operation, block, expected="OK", *, arm=None, before_frame=None, **arguments)`. `run` checks `serverInfo.buildRevision` at `initialize` before `tools/call`. A mismatch raises `MCP build identity differs from the installation`. `call` refuses `HOLD` and invalid `ok`/`isError` before recording rows. Proposals expect `SETTLED`. Lab `tools/timing_driver.py:367,376,431`. Product `standpoint/mcp.py:49,98,160`.
- `build_identity(receipt_path, release_path)` returns `(launcher, identity)`. It binds `standpoint.install-receipt/v1`, `runtime/runtime-manifest.json` (`standpoint.native-release/v1`), wheel and `standpoint.build-identity/v1` (`release_build_identity`). Keep `app/bin/standpoint`, `app/bin/python` and `standpoint/mcp.py` receipt-bound. `tools/timing_driver.py:69,104`.
- `timing_validator(path)`, `validate_row(validator, row)`, and `publish(output, rows, identity, validator_path, calls=None, *, receipt_path, release_path)` use `standpoint.timing/v1`. `publish` rechecks identity before linking `.jsonl` and `.manifest.json`. Empty or wrong-size blocks raise `missing calls in timing block`. `contracts/timing-v1.schema.json:3`, `tools/timing_driver.py:170,178,506`.
- `mines_target(result, image, ordinal)` and `reaction_target(image)` select click regions. Test-only hooks are `mcp_reply(self, *, code="
