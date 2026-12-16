# Unit R13

**R13 — authenticated run IPC and digest-bound receipt body**

Integrated: round 1 · product 84f8032 · lab 828011e

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [r0](Run-2026-12-16-R13-r0) |
| 2026-12-16 | r1 | KEEP | astra-persistent | [r1](Run-2026-12-16-R13-r1) |

## Handoff report (excerpt)

# R13 handoff

## 1. What landed

- Product `84f8032084b9df23e59d67cb807b10952bc408a1`, `<local-path>`. `src/ipc.rs`, `bindings/src/lib.rs`.
- Lab `828011e52b790992189a8417ce3d2bbd10a9c3f6`, `<local-path>`. `docs/LOG.md:274` (`accept`), `tests/rust-unit/src/ipc.rs`, `tests/cases.json`.
- `DELIVERED=2b353ccf765094d23424cf0e4b712c0a149566e2,5e6475b78d26c0c590900331efdf6fd733e757c8`. `r1/writer.json`, `r1/commits.txt`.
- `run_capabilities` advertises `standpoint.run.req/v1`, `standpoint.run.reply/v1`. Public traits added — AUSENTE. `src/ipc.rs:728`, `src/run_protocol.rs:493,810`.
- `ipc::pinned_run_capabilities(path: &Path, pin: PeerPin, host: &str) -> Result<Value>`. `ipc::RunCall::connect(path: &Path, pin: PeerPin, host: &str, session: &str, body: &[u8], ingress_ns: Option<u64>) -> Result<Self>`. `execute(&self) -> Result<RunResult>` with `reply: run_protocol::Reply`, `measurements: Value`. `cancel(&self)`, `disconnect(&self)`. `src/ipc.rs:739,1464,1763,1801`.
- `peer_pin_required`, `foreign_endpoint`, `foreign_host`, `incompatible_run`, `invalid_run_clock`, `invalid_run_message`, `invalid_run_digest`, `stale_negotiation`, `invalid_run_seal`, `invalid_run_timing`, `invalid_shadow`, `cancelled`, `disconnected`, `run_already_started`. After Start, `reply_too_large` or lost reply yields `run_reply_uncertain`. `src/ipc.rs:748,1021,1113,1396,1633,1699,1897`, `r1/review.md`.

## 2. Decisions and deviations

`run` binds SHA-256, extent, principal, host, session, ticket and timing via `RunOffer`, `RunReady`, `RunSeal`. [MEASURED] Header ≤16 KiB, `MAX_BODY` 32 MiB, run request/reply/receipt ≤8/32/1 KiB. `RunWake` wakes R05's `RunControl` through blocked output. `src/ipc.rs:234,878,1267,1385`, `src/frame.rs:7`, `src/run_protocol.rs:15`, `r0/sources.md:485`.

Queueing spends the original budget. Clamp the fresh connect interval to the operation cutoff. Expiry yields `deadline` before connect. `src/ipc.rs:1763`.

## 3. Seams and hooks

- `standpoint._native` exposes `Client.run_capabilities(host) -> str`, `Session.negotiate_run(host, body, *, ingress_ns=None) -> RunCall`, `RunCall.execute() -> str` (closed reply JSON), `cancel() -> None`, `disconnect() -> None`, `measurements: str | None`. Bind the pinned call to MCP before execute. `bindings/src/lib.rs:44,493,693,949`.
- `Report::record_shadow(&mut self, profile: Profile, evaluate: impl Fn(&StepTrace) -> Option<bool>)` feeds passive `H1/C1/V1/G1`. Measurements carry `_native_timing`, `shadow`, `ingress_ns`, `run_id`, `plan_digest`, `request_sha256`, `reply_sha256`, `seal`. `src/run_executor.rs:89,312`, `src/ipc.rs:1438`.

## 4. Tests

Overlay before `pub mod events {` per `tests/rust-unit/overlays.json:78`. Run in a disposable view with Unix sockets and GTK3/AT-SPI/Xvfb.

```sh
cargo test --locked --offline -p standpoint-engine --lib ipc::tests::r13_ -- --nocapture --test-threads=1 --include-ignored
cargo test --locked --offline -p standpoint-
