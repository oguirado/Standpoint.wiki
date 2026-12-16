# CGUARD · r0 · FIX

Unit: [[CGUARD|Unit-CGUARD]] · Day: [[2026-12-15|Day-2026-12-15]]

| Field | Value |
|---|---|
| Writer seat | sol-read |
| Effort | xhigh |
| Reviewer | Neon (Gemini), unless the review section says otherwise |
| Verdict | FIX |
| Orchestrator checks | import rc=0 · toolmap rc=0 · labcompile rc=0 · foreign_identity_commits=0 |

## Commits
- `L 4486ae8 Add installed Gate 0 issue regression guards`

## Files touched (map nodes)
- [[L/tests/test_issue_guards.py|Map-L-tests-test_issue_guards.py]]
- [[L/tools/lab.py|Map-L-tools-lab.py]]

## What the agent reported (final summary)

AUSENTE

## Review fix list
1. **Major — `L/tests/test_issue_guards.py` (`test_issue_6`): exercise `installer install` rejection of wrong host, bad pin, and corrupted artifact bytes.**
2. **Major — `L/tests/test_issue_guards.py` (`test_issue_9`): run the unsupported-language non-fallback check unconditionally on every Tesseract-capable host.**
3. **Medium — `L/tests/test_issue_guards.py` (`test_issue_12`): verify close custody receipt on the `OK` mutable-store clone branch.**
4. **Medium — `L/tests/test_issue_guards.py` (`test_issue_4` and `test_issue_5`): close the extension-digest join and installed CLI marker scan.**
5. **Medium — Negative-contrast and expiry receipts on the final committed Lab revision.**
