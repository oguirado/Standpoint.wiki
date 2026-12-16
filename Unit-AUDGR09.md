# Unit AUDGR09

**AUDGR09 — fix the confirmed GLM test/Lab audit findings of R09 (Muse Wonder findings were handled by AUDR09)**

Integrated: round 0 · product a6f17ec · lab 0850166

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | sol-read | [[r0|Run-2026-12-16-AUDGR09-r0]] |

## Handoff report (excerpt)

# AUDGR09 handoff

Receipts are relative to `<campaign-path>`. Code lines use the pins below.

## What landed

- Product `<local-path>` at `a6f17ec28845d5ace135a78973fc227ae6593091` (`Integrate DV-9 AUDR09 (round 0)`) merges `64bd4f6ccd0923248c857257252650114cdf87c0` (`standpoint/mcp.py`). New AUDGR09 product APIs, types, traits, schema IDs and errors are AUSENTE. `review.md:19`.
- Lab `<local-path>` at `085016675b6bea1248a65b14da926c948d069ffa` logs `accept`. Parent `3da83855c4c8e34e7cea442bd7ca97be7849583b` merges `04fe80a8b8e1d491681a7cf8257455dc81c36d50` (`Cover MCP ingress audit regressions`) onto `4a32dc67f2c46a6248ea3088c7891e3840538dcb`. `tests/test_dynamic_sessions.py` +190/−11 [MEASURED]. `docs/LOG.md:202`, `commits.txt:1`, `review.md:4`.

## Decisions and deviations

AUDR09 fixed B1. M1/M2/m1/m2/m3 were Lab gaps. B1 extends the post-`ACCEPTED` test, M2 uses a live pipe with a mocked client, and m3 gets dedicated escalation cases. `sources.md:290`, `review.md:19`, `review.md:22`, `review.md:30`.

## Seams and hooks

- `serve(control, source, sink, *, identity=None, cancelled=None)` serves `EndpointControl(client, host, selector)` on `sys.stdin.buffer`. `standpoint/mcp.py:36`, `standpoint/mcp.py:723`, `standpoint/cli.py:2849`.
- `EndpointControl.dispatch_mcp_call(self, name, arguments, _identity, call)` checks `call.admit()` before native propose/rejoin. `dispatch_mcp(self, name, arguments, _identity)` delegates with `None`. `standpoint/mcp.py:761`, `standpoint/mcp.py:789`.
- `_Call.bind_control(self, control)` attaches `cancel()` and `disconnect()`. `_Call.follow(self, owner)` tracks the terminal future. `_Ingress.release(self, key, owner=None)` holds IDs through flush and terminal. `standpoint/mcp.py:138`, `standpoint/mcp.py:161`, `standpoint/mcp.py:315`.
- `McpIngressTests.lane(self, dispatch=None, *, control=None, write_error=None, before_write=None, before_flush=None, output_poll=False, expose_fd=True)` exposes `write_raw=writer.write`. `tests/test_dynamic_sessions.py:825`, `tests/test_dynamic_sessions.py:912`.

## Tests added or extended

Methods in `tests/test_dynamic_sessions.py`.

| Finding | Method and line | Assertion |
| --- | --- | --- |
| B1 | `test_audr09_interrupt_after_accepted` :1548 | Poll `ACCEPTED` precedes interruption (`accepted_ns <= call.interrupted_ns`). `CANCELLED/not_sent` before input, `SETTLED/delivered` after ACK. |
| M1 | `test_r09_reserves_overflow_reply_id_through_flush` :2106 | Reuse completed and overflow-refused IDs after flush. |
| M1 | `test_audgr09_keyless_refusals_leave_pipe_usable` :2147 | `id: null` with `-32600` or `-32700`, then successful ping. |
| M2 | `test_audgr09_endpoint_status_drains_pipe_eof_and_reuses_id` :929 | Repeat ID works. Pipe EOF drains `endpoint_status` and refuses `endpoint_observe` with `disconnected` before `endpoint_frame`. |
| m1 | `test_r09_preserves_ingress_through_off_tick_release` :1897 | 
