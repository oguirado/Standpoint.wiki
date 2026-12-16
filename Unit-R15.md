# Unit R15

**R15 — resident serial adapter and exit custody (against the R05 StepExecutor trait)**

Integrated: round 3 · product da25200 · lab b1df518

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | astra-persistent | [[r0|Run-2026-12-16-R15-r0]] |
| 2026-12-16 | r1 | NOCOMMIT | astra-persistent | [[r1|Run-2026-12-16-R15-r1]] |
| 2026-12-16 | r2 | FIX | astra-persistent | [[r2|Run-2026-12-16-R15-r2]] |
| 2026-12-16 | r3 | KEEP | sol-read | [[r3|Run-2026-12-16-R15-r3]] |

## Handoff report (excerpt)

# R15 handoff

## What landed

Worktrees in `<local-path>`. Reports in `<campaign-path>`.

- `int-p` `da2520044ade2c1cd6bcc0a36daf85057d5f0fbc` merges `22a1be8b046fb86e27ddc4079f044c9aba9d3f73` and exports `vm::run_serial`. `src/vm.rs:18` · `r3/commits.txt`
- `int-l` `b1df518c36dff7c1f97536ecad631cd27d55a7c3` logs `accept` after merge of `7292b579f32bad805ef40e36e6ca6d677fe8dc44`. `docs/LOG.md:199` · `tests/v/test_prepared_vm.py:1059`
- Crate-local `SerialPty`, `SerialChild`, `SerialExit`. Public `Snapshot`, `Effect`, `Cleanup`, `SerialControl`, `Serial`, `SerialExecutor`. `src/environment.rs:909,1054,1065` · `src/run_serial.rs:529,539,552,569,604,1146`
- IDs `standpoint.prepared-vm/v1`, `standpoint-line/v1`, `standpoint.run.req/v1`, `standpoint.run.reply/v1`. `src/run_serial.rs:49,160` · `src/run_protocol.rs:493,810`
- `VM_PATH_INVALID`, `VM_RECORD_UNSAFE`, `VM_RECORD_INVALID`, `VM_RECORD_DIGEST_MISMATCH`, `VM_REVISION_MISMATCH`, `VM_PREPARATION_ID_INVALID`, `VM_RESERVED`, `VM_LOCK_UNSAFE`, `VM_PIN_MISMATCH`, `VM_IDENTITY_UNPROVED`, `VM_LAUNCH_EXITED` and `kvm_unavailable`. `src/run_serial.rs:44–350` · `src/environment.rs:1075`

## Decisions and deviations

`nix::libc` and `TIOCGPTPEER` allocate the PTY on locked dependencies. Rust relocks the slave, pins the launcher and seals assets. Lab proves PTY absence at close before devpts reuse. `src/environment.rs:906,1032` · `src/run_serial.rs:193,633` · `r3/review.md`

## Seams and hooks

`src/run_serial.rs`

```
Serial
633  reserve(home: &Path, id: &str, revision: u64, pin: &str, scope: RunScope<'_>, epoch: u64, clock: &RunClock) -> Result<Self>
716  start(&mut self, clock: &RunClock) -> Result<()>
827  ticket(&self, scope: RunScope<'_>, clock: RunClock) -> Result<Ticket>
853  snapshot(&mut self, scope: RunScope<'_>, clock: &RunClock) -> Result<Snapshot>
1162 executor<'a, 'ledger>(&'a mut self, scope: RunScope<'_>, ledger: &'ledger Ledger, request: &[u8], capabilities: &Capabilities) -> Result<SerialExecutor<'a, 'ledger>>
1066 close(&mut self, clock: &RunClock) -> Result<Cleanup>
704  pid(&self) -> Option<u32>
836  control(&self) -> SerialControl
840  text(&self) -> String
849  last_effect(&self) -> Option<&Effect>
SerialControl
593  takeover(&self)
598  close(&self)
SerialExecutor
1200 execute(&mut self, index: u8, step: &Step, window: &mut StepWindow<'_>) -> Result<Receipt>
```

Bind authenticated `RunScope`. Reserve, start, `Ticket::acquire(self) -> Result<Writer>`, then snapshot on `writer.clock()`, spend via `executor` with `Route::Serial` in `min_room_ms`. Use `Writer::step` for parent cutoffs and `Ledger::admit_run(scope, request, None)` for rejoin. `Source<Output = ()>` and R05 `StepExecutor`. `src/run_serial.rs:818,1117,1162,1199` · `src/run_journal.rs:284` · `src/run_reactor.rs:283,351,755`

## Tests added

`tests/v/test_prepared_vm.py:1059–1438`

```
test_resident_serial_original_cutoff
test_resident_serial_only_holder_spends_snapshot
test_resident_serial_r
