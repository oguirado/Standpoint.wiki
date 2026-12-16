# CRELOC · r0 · FIX

Unit: [[CRELOC|Unit-CRELOC]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | xhigh |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | FIX |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `L 3a8eb10 Require executed identities for relocation qualification`

## Files touched (map nodes)
- [[L/tests/test_relocation.py|Map-L-tests-test_relocation.py]]
- [[L/tools/lab.py|Map-L-tools-lab.py]]
- [[L/tools/live.py|Map-L-tools-live.py]]

## What the agent reported (final summary)

AUSENTE

## Review fix list
1. **[HIGH] Fix `rust_phase` workspace execution (`--test-threads=1` regression) and listing-failure attribution in `tools/lab.py`:**
2. **[HIGH] Preserve `ipc::tests::pinned_socket_refuses_before_connect_and_rechecks_after` in `private-rust-listing` / `rust-census` in `tools/lab.py`:**
3. **[MEDIUM] Support explicitly proven many-to-one assertion maps (and cross-ID/cross-harness relocations) in `require_relocation_parity` (`tools/lab.py`) and test them in `tests/test_relocation.py`:**
4. **[MEDIUM] Fix `relocation_receipt` `issues` roster validation, `standalone` skipped-case `started` flag, and explicit GUARD/PERF3 admission proofs (`tools/lab.py` + `tests/test_relocation.py`):**
