# CL5BOUND · r0 · FIX

Unit: [[CL5BOUND|Unit-CL5BOUND]] · Day: [[2026-12-16|Day-2026-12-16]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | xhigh |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | FIX |
| Orchestrator checks | fmt rc=0 · clippy rc=0 · test rc=0 passed 104 failed 0 · smoke rc=0 · import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `P 20d1df1 Retire task allocation from Product control`
- `L 156b368 Qualify live control and archive frozen task allocation`

## Files touched (map nodes)
- [[P/.github/standpoint_smoke.py|Map-P-.github-standpoint_smoke.py]]
- [[P/standpoint/cli.py|Map-P-standpoint-cli.py]]
- [[P/standpoint/session.py|Map-P-standpoint-session.py]]
- [[L/tests/support/observations.py|Map-L-tests-support-observations.py]]
- [[L/tests/test_browser_fixture_units.py|Map-L-tests-test_browser_fixture_units.py]]
- [[L/tests/test_cli.py|Map-L-tests-test_cli.py]]
- [[L/tests/test_computer_use.py|Map-L-tests-test_computer_use.py]]
- [[L/tests/test_dv2_b5.py|Map-L-tests-test_dv2_b5.py]]
- [[L/tests/test_dynamic_sessions.py|Map-L-tests-test_dynamic_sessions.py]]
- [[L/tests/test_generalise.py|Map-L-tests-test_generalise.py]]
- [[L/tests/test_install_acceptance.py|Map-L-tests-test_install_acceptance.py]]
- [[L/tests/test_owned_program_units.py|Map-L-tests-test_owned_program_units.py]]
- [[L/tests/test_public_dev.py|Map-L-tests-test_public_dev.py]]
- [[L/tests/test_session.py|Map-L-tests-test_session.py]]
- [[L/tests/test_task_profiles.py|Map-L-tests-test_task_profiles.py]]
- [[L/tools/lab.py|Map-L-tools-lab.py]]
- [[L/tools/live.py|Map-L-tools-live.py]]

## What the agent reported (final summary)

Product [CL5BOUND-p](<local-path>) commit `20d1df1fa4292a27ed3a712c6dab0daac61ba08b` (*Retire task allocation from Product control*) changes `standpoint/cli.py`, `standpoint/session.py`, and `.github/standpoint_smoke.py` (+119/−638 [MEASURED]). Lab [CL5BOUND-l](<local-path>) commit `156b3682359360d7e3b3f07e1e18bede929edcd3` (*Qualify live control and archive frozen task allocation*) changes `tools/lab.py`, `tools/live.py`, `tests/support/observations.py`, and `tests/{test_browser_fixture_units,test_cli,test_computer_use,test_dv2_b5,test_dynamic_sessions,test_generalise,test_install_acceptance,test_owned_program_units,test_public_dev,test_session,test_task_profiles}.py` (+472/−304 [MEASURED]). Product now returns `TASKS_RETIRED` or `TASK_ALLOCATION_RETIRED` before runtime setup. Ordinary historical `run` returns `RUN_RETIRED`, and recorded and borrowed native attachments retain their explicit intake. Both worktrees are clean. `cargo fmt --all`, `cargo fmt --check`, `cargo clippy --locked --workspace -- -D warnings`, `cargo test --locked --workspace`, `cargo test --locked smoke` including `smoke_packed_rgb_extent`, the isolated `standpoint.cli` and `standpoint.mcp` imports, `python3 -IB tools/tool_map.py --check`, the smoke documentation check, and both Git diff checks passed. From Lab, `PYTHONPATH=<local-path> taskset -c 0-11 python3 -B -m unittest -q test_cli.NativePlannerCliTest test_cli.CliTest test_cli.RuntimeDoctorTests test_session.AdmissionTests test_dynamic_sessions.DynamicCustodyTests test_generalise test_dv2_b5 test_browser_fixture_units test_owned_program_units` passed 74 cases [MEASURED]. `test_install_acceptance.SmokeDriverTests` and `test_install_acceptance.SmokeRelocationControls` passed 25 more [MEASURED]. `python3 -IB tools/lab.py --l5-replay --cl5bound <local-path>` passed 29 archived cases and P1 parity [MEASURED], receipt `fdab7a7adb72de1c092be1acd21b48b97103efdc078dbd23e7e5bd56ac22dbb9`. The D, R, R-program, E, P, and P-viewer manifests matched byte-for-byte across the cut. Scratch-installed parent and candidate runs passed Chrome input readback, gedit save readback, resident doctor, recorded editor replay, and serial VM fixture observation and cleanup. The candidate also produced a visible non-task viewer paint and proved teardown, receipt `37e97c7b268bb6dabe38c803a7df5b767e1a5445

## Review fix list
1. **HIGH — Preserve `test_medicion_judge.MedicionAdmissionTests` (12 active roster cases) in `L/tools/lab.py::python_tests`**:
2. **HIGH — Preserve `test_install_acceptance.PackageControls.test_generated_reference_detects_stale_command` (active roster case) in `L/tests/test_install_acceptance.py`**:
