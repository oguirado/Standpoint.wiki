# Unit AUDSH0

**AUDSH0 — fix the confirmed findings of the independent audits of SH0**

Integrated: round 1 · product 3bbfa9d · lab 7bb3faa

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | sol-read | [r0](Run-2026-12-16-AUDSH0-r0) |
| 2026-12-16 | r1 | KEEP | sol-read | [r1](Run-2026-12-16-AUDSH0-r1) |

## Handoff report (excerpt)

# AUDSH0 handoff

## What landed

- `DELIVERED=3bbfa9d30ddffbf004cea6e00b17ba51da748bd1,74563b86a4d7b5db0bc489be960230dc15189ff9`. Product `<local-path>` pins ISS56 with an empty AUDSH0 diff. `src/authority.rs:9935`, `Shadow` at `src/run_executor.rs:62`, `Receipt`, `standpoint.run.reply/v1`, `Reply` at `src/run_protocol.rs:696,809,849`. [Writer][writer]
- Lab `<local-path>` merged via `192b01755ec1808a453bc58c533d05cc694fc6a6` over `15149d0`. `7bb3faa8b10ebbc34b2a92f48b6c473c11c651cf` logs `accept` (`docs/LOG.md:278`). Lab files `tools/profile_shadow.py` (`shadow.v1` at line 41), `tests/test_profile_shadow.py`, `tests/cases.json`. [Commits](<round-record>)
- Added errors include `invalid source build`, `invalid oracle tail`, `active canary run is pending`, `canary press contradicts zero-dispatch receipt`, `canary trace has no receipt ordinal or pending intent`, `canary rejoin is pending` and `canary rejoin custody unproved`. `tools/profile_shadow.py:98,108,295,484,486,662,664`.

## Decisions and deviations

- Rejoin checks full capture and trace (state writes, keys, tail time/values/count/custody). `same_json_value(left, right)` separates booleans and numbers. Post-cutoff effects are `UNKNOWN`. In-wall post-return effects can confirm shadow rows. Native credit requires `effect_at <= returned_ms`. Tail bounds `[tail_due_ms, drain_deadline_ms]` default deadline to due. `tools/profile_shadow.py:49,90,144,355,648`. [Brief](<round-record>)
- Active rejoin returns `PENDING` prefix and `stop_index=None`. Orphaned intent returns `STOPPED`, `stop_index=verified_prefix`, and fenced `INPUT_UNCERTAIN` (`intent_without_terminal`, `dispatch_count=None`, `ack=None`, `motion=False`). Read intent yields fenced `DEVIATED` (`dispatch_count=0`). `NOT_ATTEMPTED` inherits custody (`proposal_id=None`, `dispatch_count=0`). `src/run_journal.rs:131,208`.

## Seams and hooks

- `compare(spec, capture, reports, plans, *, profiles=PASSIVE)` refuses passive `PENDING`. `passing_hops(blocks)` gates distinct profile hits on own false settlements. `main(argv=None)` takes `record [--profile PROFILE]`, with `0` pass, `1` refusal, `2` input error [CITED]. `tools/profile_shadow.py:428,677,701`.
- `run_canary(profile, spec, plans, *, drive=None, drain=None, read=None, trace=None, rejoin=None)` calls `drive(profile)`, `drain(deadline)`, `read()`, `trace()` and `rejoin()`. `CanaryInterrupted(reason, reports)` carries last replies. Replays have empty `actions`/`shadow`. `fixture`/`overlay` only. `overlay` requires a witnessed boundary. `tools/profile_shadow.py:435,562,621`.

## Tests added

Sorted, append-only `test_profile_shadow` IDs (`tests/cases.json:849`).

`CanaryTests`

```
test_journal_rejoin_requires_a_silent_not_attempted_suffix
test_overlay_requires_a_witnessed_boundary_and_private_lineage
test_pending_action_bindings_require_an_admitted_input_ordinal
test_pending_p
