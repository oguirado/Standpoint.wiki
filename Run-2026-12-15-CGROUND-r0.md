# CGROUND · r0 · KEEP

Unit: [[CGROUND|Unit-CGROUND]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | xhigh |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | KEEP |
| Orchestrator checks | fmt rc=0 · clippy rc=0 · test rc=0 passed 97 failed 0 · smoke rc=0 · import rc=0 · toolmap rc=0 · foreign_identity_commits=0 |

## Commits
- `P 526c6d4 Move fixture target projection into resident authority`
- `L 0a366a0 Verify resident target publication parity`

## Files touched (map nodes)
- [[P/src/authority.rs|Map-P-src-authority.rs]]
- [[P/src/planner/ground.rs|Map-P-src-planner-ground.rs]]
- [[P/src/planner/mod.rs|Map-P-src-planner-mod.rs]]
- [[L/tests/rust-unit/src/authority.rs|Map-L-tests-rust-unit-src-authority.rs]]

## What the agent reported (final summary)

Product `526c6d4be0aa8975893f1b351855297f756d9c0a` (“Move fixture target projection into resident authority”) moved `fixture_targets` into `src/authority.rs`, removed its planner re-export, and changed `src/authority.rs`, `src/planner/ground.rs`, and `src/planner/mod.rs` (+32/−34 lines [MEASURED]). Lab `0a366a0eb00683aa4369a4216162679c2e8a8552` (“Verify resident target publication parity”) changed `tests/rust-unit/src/authority.rs` (+226/−5 lines [MEASURED]). Format, Clippy, workspace tests, `smoke_packed_rgb_extent`, CLI/MCP imports, tool-map validation, and paired link checks passed. The focused Lab cases matched exact publication bytes on both revisions for Fixture, Program, Browser, and non-fixture states. The native probe accepted the same caller-supplied action on both revisions and rejected the substituted choice with `changed_ground_publication` and the old grant with `stale_frame`. The truncation control required `incomplete_ground_targets`, and a missing selected value yielded an empty choice list. The o200k census including locks measured ΔP −24, ΔL +1,949, and combined +1,925 tokens [MEASURED]. The full Lab overlay remains blocked by pre-existing profile test compilation errors. Serial LAND owns the map, roster, and `lab.lock` updates. Both worktrees are clean. [Exact commands and verification receipts](<tmp-path>) DELIVERED=526c6d4be0aa8975893f1b351855297f756d9c0a,0a366a0eb00683aa4369a4216162679c2e8a8552

## Review fix list
- none (KEEP or no review)
