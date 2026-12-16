# Unit AUDR09

**AUDR09 — fix the confirmed findings of the independent audits of R09**

Integrated: round 0 · product a6f17ec · lab 4a32dc6

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | astra-persistent | [[r0|Run-2026-12-16-AUDR09-r0]] |

## Handoff report (excerpt)

# AUDR09 handoff

Round evidence is under `<campaign-path>`. Code coordinates use the integration pins.

## 1. What landed

- Product `<local-path>` at `a6f17ec28845d5ace135a78973fc227ae6593091` changes `standpoint/mcp.py`.
- Lab `<local-path>` merge `724ffad88da8b1a479ac7bfc9ad56aaa772772e1` changes `tests/test_dynamic_sessions.py`, `tests/test_bound_control.py` and `tests/test_loaded_host.py`. Pin `4a32dc67f2c46a6248ea3088c7891e3840538dcb` adds `accept` in `docs/LOG.md:201`.
- `DELIVERED=64bd4f6ccd0923248c857257252650114cdf87c0,22a526de8f3ea418a41cf279e86a1ec68921f3d8` (Product, Lab). `oguirado <<email>>`. R09 parents `176fc174ca7ef1a5ddbbf51342f2d2f31ad8b4c0` and `dcdf019d493659c5e5def21bf3ebc34c496b8018`. `writer.json`, `commits.txt`, `heads`, `parents`.
- `serve(control, source, sink, *, identity=None, cancelled=None)` now uses `_Ingress` for every stream. `EndpointControl.dispatch_mcp_call(self, name, arguments, _identity, call)` is new. `dispatch_mcp(self, name, arguments, _identity)` delegates with `call=None`. New types, traits and schema IDs are AUSENTE. `standpoint/mcp.py:36`, `:326`, `:720`, `:761`, `:764`.

## 2. Decisions and deviations

Muse findings confirmed. `timeout_ms=0` poll owners stay interruptible after `ACCEPTED`. The journal makes pre-input `CANCELLED/CANCELLED_BEFORE_INPUT` and deadline `REFUSED/REFUSED` replayable with `dispatch_count=0`. Post-encode admission for `endpoint_propose` and `endpoint_rejoin` retains `frame` on refusal. Non-fd ingress handles cancellation. Lab stubs use cooperative dispatch. `sources.md:231`, `writer.json`, `review.md`, `standpoint/mcp.py:417`, `:434`, `:789`.

## 3. Seams and hooks

- Supply `dispatch_mcp_call(name, arguments, identity, call)` or use the canonical `Dispatcher.dispatch_mcp(self, tool, params, identity)`. Other dispatchers receive `-32000` with `unsupported_dispatcher`. CLI entry at `standpoint/cli.py:2849`. `standpoint/mcp.py:533`, `standpoint/control.py:358`.
- The original live `PROPOSE` carries `request.mcp_call`. Use `_Call.bind_control(self, control)` with `cancel()` and `disconnect()`, and `refusal(self, now_ns)` at the final pre-input boundary. `admit(self, context=None)` checks refusal and spends a supplied context atomically. `follow(self, owner)` uses `TransportCoordinator.responses[request_id][1]`. `standpoint/mcp.py:116`, `:126`, `:138`, `:161`, `:518`, `standpoint/coordinator.py:3317`.
- Replay by logical `request_id` and canonical digest under original authority without spending context. Preserve `NO_LEASE`, `REQUEST_ID_CONFLICT`, `UNCERTAIN_OUTCOME` and competing terminals. Recover through `standpoint_wait_verify` with `original_request_id`. `standpoint/mcp.py:434`, `tests/test_dynamic_sessions.py:1144`, `review.md:11`.

## 4. Tests added and how to run

`tests/test_dynamic_sessions.py` extends `McpIngressTests`.

- `:929` `test_audr09_endpoint_re
