# CRELOC · r1 · KEEP

Unit: [[CRELOC|Unit-CRELOC]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | high |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | KEEP |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `L de15996 Fix relocation execution parity and evidence joins`

## Files touched (map nodes)
- [[L/tests/test_relocation.py|Map-L-tests-test_relocation.py]]
- [[L/tools/lab.py|Map-L-tools-lab.py]]
- [[L/tools/live.py|Map-L-tools-live.py]]

## What the agent reported (final summary)

Product `CRELOC-p` is at `e88506deafc39abc6f40c41ea7db8b344c291446`, “Integrate DV-9 REL11 (round 1)” (+0/−0 lines). Lab `CRELOC-l` advanced from `3a8eb1071a6ff722ae5daa72965ef07899f2a203` to `de1599636d68f42d8f9d9f41a02d5494ff044329`, “Fix relocation execution parity and evidence joins.” The commit changes `tools/lab.py` (+231/−57), `tools/live.py` (+39/−26), and `tests/test_relocation.py` (+244/−6) [MEASURED]. The Lab runner now attributes listing failures to B, retains `ipc::tests::pinned_socket_refuses_before_connect_and_rechecks_after` in the census, requires execution evidence for relocated or consolidated cases, includes `test_issue_23_expiry` in the default issue roster, and records missing calibration, Chrome close, and response timing proofs as blockers. The requested `taskset -c 0-11` Product checks passed with `CARGO_TARGET_DIR=<local-path>` and `CARGO_BUILD_JOBS=8`: `cargo fmt --all`, `cargo clippy --locked --workspace -- -D warnings`, and `cargo test --locked --workspace`. The `<tmp-path>` isolated import of `standpoint.cli` and `standpoint.mcp`, `python3 -IB tools/tool_map.py --check`, map link verification, Python compilation, and `git diff --check` passed. From `CRELOC-l`, `STANDPOINT_PRODUCT=<local-path> PYTHONPATH=<local-path> taskset -c 0-11 python3 -B -m unittest -v test_relocation test_public_dev.LabRunnerControls` passed 23/23 [MEASURED]. The controls rejected an ignored case that was selected but never run, forged success, duplicate IDs, an unproved merge, a changed pin, ambiguous insertion, and failed restoration. Both public Rust repeats matched 223 starts and successful terminals, `smoke_packed_rgb_extent` passed, and the forced-serial contrast reproduced the PyO3 panic with exit 101 and 219 missing cases [MEASURED]. The `sp_tokens.py` census with `o200k_base`, including locks, measured ΔP 0, ΔL +5,164, combined +5,164 [MEASURED]. `run.sh --mode exact-release --scope full` returned `B=FAIL` at `revision-selection` before and after the commit because Product `lab.lock` pins `312726c83eddfa92d34398efa80dce839344741e`. The Lab and Product Cargo locks also differ. Full installed qualification, forced live ignored coverage, and real installed GUARD/PERF3 receipts are AUSENTE — no inventar.

AGENT_USE: Used the diagnosis’s `raw_exit`, `started`, `missing`, and PyO3 panic fields. Engine `tails`, `contention`, `cost`, `ledger --floor`, `locate.fun

## Review fix list
- none (KEEP or no review)
