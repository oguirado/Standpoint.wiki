# CL5BOUND · r1 · KEEP

Unit: [[CL5BOUND|Unit-CL5BOUND]] · Day: [[2026-12-16|Day-2026-12-16]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | high |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | KEEP |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `L d7a1fb1 Restore Lab checks after task retirement`

## Files touched (map nodes)
- [[L/tests/test_install_acceptance.py|Map-L-tests-test_install_acceptance.py]]
- [[L/tools/lab.py|Map-L-tools-lab.py]]

## What the agent reported (final summary)

Product `15f833612d76ef7c381985ddebf291e9b82fd0ef` (`Sync sp/dv9-int into CL5BOUND`) had +0/−0 lines [MEASURED]. Lab commit `d7a1fb10707d8fd062c67383420c40f72768cc07` (`Restore Lab checks after task retirement`) changed `tools/lab.py` (+12/−2) and `tests/test_install_acceptance.py` (+20/−2) [MEASURED]. `python_tests` now supplies the pinned `LinuxProfiles` reader only during `MedicionAdmissionTests.setUpClass` and restores the original method after the run. `PackageControls.test_generated_reference_detects_stale_command` now initializes `historical_run_suite()` in the isolated `tools/derive_docs.py` child. With `CARGO_TARGET_DIR=<local-path>` and `CARGO_BUILD_JOBS=8`, `taskset -c 0-11 cargo fmt --all`, `taskset -c 0-11 cargo clippy --locked --workspace -- -D warnings`, and `taskset -c 0-11 cargo test --locked --workspace` passed, with 104 Rust tests passed and 3 ignored [MEASURED]. `(cd <tmp-path> && python3 -IB -c "import sys; sys.path.insert(0, '<local-path>'); import standpoint.cli, standpoint.mcp")`, `python3 -IB tools/tool_map.py --check`, and Git whitespace checks passed [MEASURED]. From `<local-path>`, the exact focused command was `STANDPOINT_DOCS_PRODUCT=<local-path> taskset -c 0-11 python3 -IB -c 'import json, os, subprocess, sys, tempfile; from pathlib import Path; from unittest.mock import patch; p = Path(os.environ["STANDPOINT_DOCS_PRODUCT"]); l = Path.cwd(); sys.path[:0] = [str(p), str(l), str(l / "tests")]; from tools.lab import python_tests; from standpoint import computer_use; r = subprocess.check_output(["git", "-C", p, "rev-parse", "HEAD"], text=True).strip(); s = "static-import-diagnostic"; t = tempfile.TemporaryDirectory(); patch.object(computer_use, "_planner_extension", return_value=(None, {"revision": r, "sha256": s})).start(); ids = [i for i in json.loads((l / "tests/cases.json").read_bytes())["python"] if ("MedicionAdmissionTests." in i and ".test_real_kit_" not in i) or i.endswith((".test_generated_reference_detects_stale_command", ".test_failed_lease_projection_closes_the_single_use_open"))]; sys.exit(python_tests(l, Path(t.name) / "result.json", r, s, ids))'`. All 13 selected cases passed [MEASURED]. The focused run used a synthetic native-origin record to isolate Python imports. The external Medición kit was AUSENTE. The run including its case reached all 14 cases with 13 passes and 1 skip, which prod

## Review fix list
- none (KEEP or no review)
