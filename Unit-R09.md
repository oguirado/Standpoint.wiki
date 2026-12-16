# Unit R09

**R09 — MCP ingress and cancellation**

Integrated: round 3 · product 176fc17 · lab dcdf019

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [[r0|Run-2026-12-16-R09-r0]] |
| 2026-12-16 | r1 | FIX | sol-read | [[r1|Run-2026-12-16-R09-r1]] |
| 2026-12-16 | r2 | FIX | sol-read | [[r2|Run-2026-12-16-R09-r2]] |
| 2026-12-16 | r3 | KEEP | sol-read | [[r3|Run-2026-12-16-R09-r3]] |

## Handoff report (excerpt)

# R09 — MCP ingress and cancellation

## What landed

Pins under `<local-path>`. Receipts under [R09](<round-record>).

- Product `int-p@176fc174ca7ef1a5ddbbf51342f2d2f31ad8b4c0` merges `7beda62b830afb6f8a7c1b442fc9fb01b1e51018` (`standpoint/mcp.py`).
- Lab `int-l@dcdf019d493659c5e5def21bf3ebc34c496b8018` logs `accept` (`docs/LOG.md:195`). Parent `28388f0e1a30ba9e8a1c00a0388ce4f4d658bf37` merges `e9d4a517eebf4c3a7eba478e2fba6ce0960d784b` (`tests/test_dynamic_sessions.py`). Neon `KEEP`. `r3/commits.txt` [Review]
- `serve(control, source, sink, *, identity=None, cancelled=None)` gains bounded stdio, `notifications/cancelled` (`params.requestId`) and `timing.stages` entry `queue_wait`. New public functions, types, traits and schema IDs are AUSENTE. `standpoint/mcp.py:35,204,477,576`
- `-32000` [MEASURED] uses `error.data.reason` (`deadline`, `cancelled`, `disconnected`, `queue_overflow`). Repeated overflow raises `ConnectionError("MCP pending queue overflow")`. At context spend, expiry yields `REFUSED`, interruption yields `CANCELLED` (proposal status `CANCELLED_BEFORE_INPUT`). `standpoint/mcp.py:79,240,427,446`

## Decisions and deviations

Astra kept the handoff within R09’s writable files because R12–R14 own the consumers. Lab bridges the executor in `production_owner_boundary(self, *, after_ack=False, bind_gate=None)`. `r0/sources.md:448` · `astra_r2.md`

## Seams and hooks

- `_dispatch_bound_call(dispatcher, tool, params, identity, call)` sets `request.started` from ingress, calls `_Call.admit(self, context=None)` at spend, and attaches `request.mcp_call` as metadata for `standpoint_propose` with `dry_run=False`. `_Call.__deepcopy__(self, _memo)` returns self and preserves `canonical(request)` and the journal digest. `standpoint/mcp.py:103,118,385,415,434` · `tests/test_dynamic_sessions.py:1130`
- `_Call.refusal(self, now_ns)` checks latched reason, then `deadline_ns`. `bind_control(self, control)` takes `cancel()` and `disconnect()`. `_bound` is independent of `_finished`. First bind after `ACCEPTED` and `finish(self)` delivers a latched wake once without retaining the handle. Call the wake from `interrupt(self, reason, when)` outside both locks. Rebind raises `RuntimeError("RPC control already bound")`. `standpoint/mcp.py:108,130,143,154`
- R12 carries `RunClock` and `Ticket::control(&self) -> Control` to final send in `src/authority.rs` and `src/run_executor.rs`. R13 routes `Control::cancel(&self)` / `Control::disconnect(&self)` via `src/ipc.rs` and `bindings/src/lib.rs`. R14 binds the original in `standpoint/coordinator.py`, registers run in `standpoint/mcp.py` and proves unpatched barriers in `tests/test_bound_control.py`. `src/run_reactor.rs:21,231,234,279` · `astra_r2.md:41`

## Tests added

`McpIngressTests` at `tests/test_dynamic_sessions.py:823`

```text
test_r09_shipped_dispatcher_rechecks_after_validation
test_r09_late_bind_control
test_r09_accepted_before_bind
test_r09_proposal_owner_boundary_befo
