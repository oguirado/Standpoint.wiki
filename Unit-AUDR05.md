# Unit AUDR05

**AUDR05 — fix the confirmed findings of the independent audits of R05**

Integrated: round 1 · product 988ecdf · lab cb064ca

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-AUDR05-r0]] |
| 2026-12-16 | r1 | KEEP | astra-persistent | [[r1|Run-2026-12-16-AUDR05-r1]] |

## Handoff report (excerpt)

# DV-9 AUDR05 handoff

Reports are under `<campaign-path>`. Coordinates use the pins below.

## 1. What landed

- Product `int-p` `988ecdf677cf9f01aee4cd46ce0c635cf5cd7aa3` merges `eb5db07e0fbfebae30c68eb39c3eced5a16d9fda` (`src/run_reactor.rs`). R05 base `b605989929cb87a164851e241b9dec21459fecf5`. `r1/commits.txt:1`
- Lab `int-l` `cb064ca67e93adec2136b59af82121e035f1fe2d` logs `accept` (`docs/LOG.md:194`). Merge `de72d437bfc25e9918a9dfe901b6df7379d29704` brings in `8981ce1d7717ffcf47e600ff57bdd7f88fffd51d` (`tests/rust-unit/src/run_reactor.rs`). R05 base `7fe76278171c1a85d6b29e0d08f2097d7af122b7`. `r1/commits.txt:2`
- New `PendingInput<'step, 'writer>`, `InputTransport<T>`, `prepare_input`, `send`. Revised `dispatch`. Schema IDs AUSENTE. `src/run_reactor.rs:645,652,660,697,705`

## 2. Decisions and deviations

- Muse blocker. `PendingInput::handoff` holds the admission guard through `write`. Pre-write refusals include `takeover`, `closed`, `cancelled`, `disconnected`, `event_order`, `stale_probe`, `invalid_read_step`, `already_dispatched` and `deadline` (room included). Post-write interruption returns sticky `input_uncertain`. An uninterrupted write/finish error keeps its code and fences the owner. `src/run_reactor.rs:238,624,712`
- Muse major. `Phase::Arming` credits same-thread additions against pre-arm topology. Drops, same-stamp replacements and foreign adds fence successors with `event_order`, preserving an existing request fault. Muse minor. `OnUnwind` fences a retained writer with `input_uncertain` when a write panic resumes unlocked. `r0/sources.md:294`, `src/run_reactor.rs:149,404,538,729`

## 3. Seams and hooks

Register before observation or on the arm thread. Fence every source. Observe before input and publish contiguous stamps. `src/run_reactor.rs:404,428,473,559,645,652,705`

```rust
Owner::consumer(&self, transport: Transport, initial: Stamp) -> Result<Consumer>
Consumer::event(&mut self, stamp: Stamp) -> Result<()>
Source::arm(&mut self, window: &StepWindow<'_>) -> Result<()>
StepWindow::observe<S: Source + ?Sized>(&mut self, source: &mut S) -> Result<S::Output>
StepWindow::prepare_input(&mut self, kind: Input) -> Result<PendingInput<'_, 'writer>>
StepWindow::dispatch<T>(&mut self, kind: Input, transport: impl InputTransport<T>) -> Result<T>
PendingInput::send<T>(self, transport: impl InputTransport<T>) -> Result<T>
```

`InputTransport<T>` has `Prepared` and `Sent`. `FnOnce(Instant) -> Result<T>` adapts the immediate write. `src/run_reactor.rs:660,676`

```rust
fn prepare(self, deadline: Instant) -> Result<Self::Prepared>
fn write(ready: &mut Self::Prepared, deadline: Instant) -> Result<Self::Sent>
fn finish(ready: Self::Prepared, sent: Self::Sent) -> Result<T>
```

## 4. Tests added

Append the pinned Lab fragment to `src/run_reactor.rs` in a scratch product export. Run `cargo test --lib run_reactor_tests` there. `tests/rust-unit/overlays.json:78`, `r1/review.md:24`

r0 `tests/rust-unit/src/run_reactor.rs:728,1323,148
