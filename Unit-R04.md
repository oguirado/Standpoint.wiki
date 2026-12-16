# Unit R04

**R04 — durable run identity and prefix (atomic barriers)**

Integrated: round 2 · product 60b9dee · lab 8b0ef6f

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-R04-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | astra-persistent | [[r1|Run-2026-12-16-R04-r1]] |
| 2026-12-16 | r2 | KEEP | astra-persistent | [[r2|Run-2026-12-16-R04-r2]] |

## Handoff report (excerpt)

# R04 handoff

## 1. What landed

Product `<local-path>` `60b9dee03f88fdd5d1e30c38d18af469848368e8` lands `src/action.rs:18` and new `src/run_journal.rs:1`.

Lab `<local-path>` `8b0ef6f03a8a440147695644fa5887c217c3a25b` logs `accept` over `1c907efbe25457008d47ae898a5d56b492f3cf4e`. `docs/LOG.md:187`, `tests/rust-unit/src/action.rs:8`, `tests/rust-unit/overlays.json:8`.

`DELIVERED=ef0d0715ee2e6a15bf26e860d9877cfd4906ab48,2816609ae2ab518151aa2419a200672f2b497b05` (`oguirado`). Neon `KEEP`. See `<campaign-path>` for `r2/writer.json`, `r2/commits.txt`, `r2/review.md:41`.

`action::run_journal` exports `RunScope<'a>` (`&'a str` fields `principal`, `incarnation`, `session`), `RunAdmission<'a>` (`Execute(Run<'a>)`, `Rejoin(Reply)`), `Run<'a>`, `Barrier::{Claim,Intent,Terminal}`, `JournalTiming { barrier: Barrier, index: Option<u8>, journal_sync_ns: u64 }`. Wire IDs `standpoint.run.req/v1`, `standpoint.run.reply/v1`. `src/run_journal.rs:20,417`, `src/run_protocol.rs:493,810`.

Errors include `wrong_binding`, `unknown_run`, `run_fenced`, `invalid_step_index`, `invalid_proposal`, `receipt_mismatch`, `reply_too_large`, `proposal_limit`, `journal_capacity`, `corrupt_journal`, `invalid_journal`, `journal_unavailable`. `src/run_journal.rs:167,199,284,456`, `src/action.rs:699,733,747`.

## 2. Decisions and deviations

- `run-{key}.json` seals scoped `binding`, `run_id` and canonical R01 `plan_digest` before input. Step digests, ordinal and native `proposal_id` bind receipts. Replay via identical `Execute` or ID-only `Rejoin`. Changed canonical body yields `run_body_changed`. `src/run_journal.rs:69,111,284`.
- [CITED] Preallocate two inodes under 32 entries/history, 512 KiB, 4,096 files and 16 wire steps. Claim, intent and terminal sync file + directory (four syncs per step). Exchange enables rollback. `Ledger::write(create=false)` requires the name to exist. `src/action.rs:21,747`, `src/run_journal.rs:349,376`, `src/run_protocol.rs:18`.
- `wait_until` requires `wait_outcome="verified"` to settle. `StepKey.wait` stays optional to preserve legacy seals. `State`/`Value`/`Document` prove no wait by digest. `Region` lacking proof needs matching `Execute`. `src/run_journal.rs:69,91,184,310`.

## 3. Seams and hooks

- `Ledger::admit_run(&self, scope: RunScope<'_>, bytes: &[u8], live: Option<&Observation<'_>>) -> Result<RunAdmission<'_>>`. Use authenticated scope. Fresh claims need `live`. `src/run_journal.rs:284`.
- `Run::step(&mut self, index: u8, proposal: Option<&str>, epoch: u64, sequence: u64, dispatch: impl FnOnce(&Step, &mut Receipt) -> Result<()>) -> Result<&Receipt>`. Revalidate grants in `dispatch`. Known stops return `Ok(())`. `src/run_journal.rs:452`.
- `Run::plan(&self) -> &Plan`, `Run::timing(&self) -> &[JournalTiming]`. Whole-barrier timing via `dispatch`. Test hook `Ledger::before_sync: fn(&File) -> std::io::Result<()>`. `src/run_journal.rs:47,437`, `src/action.rs:638`.

## 4. Tes
