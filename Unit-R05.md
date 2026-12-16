# Unit R05

**R05 — bounded owner scheduler, clock and the profile/transport traits**

Integrated: round 3 · product b605989 · lab 7fe7627

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [[r0|Run-2026-12-16-R05-r0]] |
| 2026-12-16 | r1 | FIX | astra-persistent | [[r1|Run-2026-12-16-R05-r1]] |
| 2026-12-16 | r2 | NOCOMMIT | astra-persistent | [[r2|Run-2026-12-16-R05-r2]] |
| 2026-12-16 | r3 | KEEP | astra-persistent | [[r3|Run-2026-12-16-R05-r3]] |

## Handoff report (excerpt)

# DV-9 R05 handoff

Rounds under `<campaign-path>`.

## 1. What landed

Product `b605989929cb87a164851e241b9dec21459fecf5`, Lab `7fe76278171c1a85d6b29e0d08f2097d7af122b7`. Neon `KEEP`, Lab `accept`. `DELIVERED=62fcc240f0cd4b55b445a98c3c7f199de31819d7,dd05096b286a780a40374a6b1f32993adbaca23a`. `r3/commits.txt`, `r3/review.md`, `docs/LOG.md:190`.

`src/lib.rs:13` adds `pub mod run_reactor`, `:515` adds crate-visible `RequestBudget::ingress(&self) -> Instant`. Lab `tests/rust-unit/overlays.json:78` appends `tests/rust-unit/src/run_reactor.rs`.

Schema IDs AUSENTE. `src/run_reactor.rs:146,198,324,374,394,570` faults `takeover, closed, input_uncertain, queue_overflow, cancelled, disconnected, deadline, invalid_timeout, consumer_busy, event_order, event_overflow, invalid_read_step, already_dispatched, stale_probe`.

## 2. Decisions

Ingress budgets queueing, cleanup and reply. Steps honor parent, lease, local, observation and provider cuts. [CITED] Browser/tab/navigation room 4/6/9 s. Arm, drain, fence, snapshot, probe. Fresh probes establish proof. Interrupted reader swaps fence successors, preserving the error. `src/run_reactor.rs:28,78,318,493,517`.

## 3. Seams

Product `src/run_reactor.rs`. `r0/sources.md:231`.

```text
:20 RunClock::new(parent: RequestBudget, timeout_ms: u32, lease: Instant,
  cleanup_reserve: Duration, response_reserve: Duration) -> Result<Self>
  {work_end, cleanup_end, response_end}(&self) -> Instant
:70 Input::{Direct, Browser, Tab, Navigation}
  room(self) -> Duration
:129 Owner::queue(&self, RunClock) -> Result<Ticket>
  {takeover, close, input_uncertain}(&self)
:186 Control::{cancel, disconnect}(&self)
:239 Ticket::control(&self) -> Control
  acquire(self) -> Result<Writer>
:295 Writer::step(&mut self, step: &Step, observation: Instant,
  provider: Instant) -> Result<StepWindow<'_>>
  clock(&self) -> &RunClock, queue_wait(&self) -> Duration, timing(&self) -> Timing
:341 Transport::{X11, Cdp, Atspi, Serial, Process}
:351 Stamp { generation: u64, sequence: u64 }
:371 Owner::consumer(&self, Transport, Stamp) -> Result<Consumer>
:387 Consumer::event(&mut self, Stamp) -> Result<()>, overflow(&mut self)
:421 Watermark::stamp(&self, Transport) -> Option<Stamp>
:426 Probe<T>::{Ready(T), At(Instant), Silent}
:436 Source
  type Output
  {arm, drain, fence}(&mut self, window: &StepWindow<'_>) -> Result<()>
  probe(&mut self, baseline: &Watermark, window: &StepWindow<'_>)
  -> Result<Probe<Self::Output>>
:448 StepWindow<'a>::deadline(&self) -> Instant, check(&self) -> Result<()>
:493 observe<S: Source + ?Sized>(&mut self, source: &mut S) -> Result<S::Output>
:564 dispatch<T>(&mut self, kind: Input, send: impl FnOnce(Instant) -> Result<T>)
  -> Result<T>
:587 StepExecutor<Output = Receipt> for R15
  execute(&mut self, index: u8, step: &Step, window: &mut StepWindow<'_>)
  -> Result<Output>
:591 HoverQualifier for R06 X11, R07 CDP, R10 raster. False keeps hover wait.
  type Target: ?Sized
  qualify_hover(&mut self, target: &Self::
