# CGUARD · r1 · KEEP

Unit: [[CGUARD|Unit-CGUARD]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | high |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | KEEP |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `L ee9ddec Tighten installed issue guard oracles`

## Files touched (map nodes)
- [[L/tests/test_issue_guards.py|Map-L-tests-test_issue_guards.py]]

## What the agent reported (final summary)

Product `465364b7c3442dc288d23582dad653e660dd794d` (`Integrate DV-9 PERF6 (round 1)`) had no file changes. Lab `ee9ddec51c12b2cc8a2c39519ea98c494f5e504c` (`Tighten installed issue guard oracles`) changed only `tests/test_issue_guards.py` (+74/−26 lines [MEASURED]). The Product and combined Lab token deltas were 0 and +611 respectively, including locks [MEASURED]. `taskset -c 0-11 cargo fmt --all`, `taskset -c 0-11 cargo clippy --locked --workspace -- -D warnings`, `taskset -c 0-11 cargo test --locked --workspace`, the `<tmp-path>` Python import check, Lab compilation, `git diff --check`, `tools/tool_map.py --check`, the docs check, and `smoke_packed_rgb_extent` passed. From the Lab worktree, `taskset -c 0-11 <local-path> -IB tools/lab.py --issue-guards <local-path> <tmp-path> <tmp-path>` reached all 15 cases with 12 passes, 3 partial skips, and zero failures [MEASURED]. The run returned `HOLD` because Spanish OCR data, an x86_64 runner, and `pamstereogram` were AUSENTE. Both OCR lanes verified `eng` and refused `zzz`, the mutable clone recorded `CLOSED` with empty ownership paths, `eog` returned `INVALID_CURSOR` for a foreign cursor, and the published aarch64 installer rejected `wrong_release_architecture`, `release_pin_mismatch`, and `artifact_drift` before passing the clean install sequence. The parent lacked the required roster, and 21 planted controls failed for their expected reasons [MEASURED], including a suppressed execution. The initial contrast tally expected a single `test_issue_22` failure. The verified tally checked all three intended subtest failures. The same runner with `expiry.json test_issue_23_expiry` returned `PASS` with `invalid_context` and recovery terminal `184522eee3544c1b980406b2d43a6dd2`. Pre-existing Lab bytecode files remain untracked. [Installed receipt](<tmp-path>) · [Verified negative contrasts](<tmp-path>) · [Expiry receipt](<tmp-path>)

DELIVERED=465364b7c3442dc288d23582dad653e660dd794d,ee9ddec51c12b2cc8a2c39519ea98c494f5e504c

## Review fix list
- none (KEEP or no review)
