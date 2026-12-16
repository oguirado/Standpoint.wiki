# CARCHIVE · r1 · KEEP

Unit: [[CARCHIVE|Unit-CARCHIVE]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | high |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | KEEP |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · labjson rc=0 · foreign_identity_commits=0 |

## Commits
- `L 268db19 Fix L5 archive replay verification`

## Files touched (map nodes)
- [[L/compat/l5/manifest.json|Map-L-compat-l5-manifest.json]]
- [[L/compat/l5/replay.py|Map-L-compat-l5-replay.py]]

## What the agent reported (final summary)

Product remains at `c949368cda362ec54759f0575c9ca96a72e4c6c6` (`Integrate DV-9 INST2 (round 3)`), with no new commit and +0/−0 lines [MEASURED]. Lab commit `268db1980544f9fb227e072576edb431aa676fb5` (`Fix L5 archive replay verification`) changed `compat/l5/manifest.json` (+38/−24) and `compat/l5/replay.py` (+16/−4) [MEASURED]. Product `cargo fmt --all`, `cargo clippy --locked --workspace -- -D warnings`, and `cargo test --locked --workspace` passed under `taskset -c 0-11` (97 passed, 2 ignored [MEASURED], including a passing `smoke_packed_rgb_extent`). The Python `standpoint.cli` and `standpoint.mcp` import from `<tmp-path>`, `python3 -IB tools/tool_map.py --check`, and `git diff --check` also passed. After `python3 -m compileall -q compat/l5`, the Lab command `taskset -c 0-11 python3 -IB tools/lab.py --l5-replay <local-path>` passed in default archive mode and with `--mode parent`, `--mode live`, `--mode verify`, and `--mode negative`. Archive and parent executed identical IDs (6 Rust and 43 Python [MEASURED]), and live passed 2 Rust and 8 Python cases [MEASURED]. The controls rejected unexpected mirror entries, symlinks, fixture and Unicode byte mutations, a wrong revision, a missing test ID, and a reintroduced failing required case. The B1 fixture-lock verifier reported the exact changed SHA-256 `698ed533b62ead5000770f8f9ba1e23a8344639f04475825fcd665e5e53fdf02`. The manifest records the 6 pre-existing frozen-pair failures [MEASURED]. Installed release qualification is AUSENTE. The `o200k_base` deltas including locks were +0 Product, +299 Lab, and +299 combined [MEASURED].  
DELIVERED=c949368cda362ec54759f0575c9ca96a72e4c6c6,268db1980544f9fb227e072576edb431aa676fb5

## Review fix list
- none (KEEP or no review)
