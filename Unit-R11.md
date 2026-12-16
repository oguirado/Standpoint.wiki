# Unit R11

**R11 — private fresh grounding, successor credit and the native `match` locator**

Integrated: round 2 · product 4f9b3e0 · lab 05d0784

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | FIX | astra-persistent | [r0](Run-2026-12-16-R11-r0) |
| 2026-12-16 | r1 | KEEP | astra-persistent | [r1](Run-2026-12-16-R11-r1) |
| 2026-12-16 | r2 | KEEP | astra-persistent | [r2](Run-2026-12-16-R11-r2) |

## Handoff report (excerpt)

# R11 handoff

P/L `int-p`/`int-l` under `<local-path>`. Rounds under `<campaign-path>`.

## What landed

P `4f9b3e0eca2e489d82f312970ffb0331a0fc89f1` merges `3090e55786038b63325ac4a19d999b4bfb78beba` (`src/authority.rs:3`, `src/run_grounding.rs:745`). L `05d0784688f4c2b782f8e1b70d2702bb7c40539c` logs accept (`docs/LOG.md:253`) after `03c4cd9` merged `4c2c2d2d7b0fbcf7249fc528d773411c9689b026` (`tests/rust-unit/src/authority.rs:1089`). `r2/commits.txt`.

Public additions AUSENTE. `standpoint.run.req/v1`, `standpoint.run.reply/v1`, `Locator`, `Relation` at `src/run_protocol.rs:493,810,166,147`.

## Decisions and deviations

- Damage seeds fresh full `match` scans of `search` against server-held RGB within `await_ms`. Press rechecks the unique hit. Repeats require disappearance. Errors `incomplete_search`, `match_timeout`, `ambiguous_target`. `src/run_grounding.rs:194,611,975,1029`.
- Terminal receipt gates reuse of independent capture J. [CITED] Two-credit ceiling. `stale_frame`, `unjoined_effect`, `receipt_mismatch`. `src/run_grounding.rs:717,1155,1182`.
- AT-SPI proves `Child`, `ControlledBy`, `LabelledBy` and `FocusSuccessor`. Chrome proves focus succession. Step anchors need committed targets. `r0/sources.md:521`, `src/run_grounding.rs:1266,1484,1715`.

## Seams and hooks

R12 uses private `Grounding<'b>`. `src/run_grounding.rs:887,918,926,1095,1182,2028`.

```text
begin(binding: &'b mut Binding, id: &str, window: &StepWindow<'_>) -> Result<Self>
frame(&self) -> Result<&Frame>
trace(&self) -> Trace
visual<'s>(&mut self, step: &'s Step, window: &StepWindow<'_>) -> Result<VisualGuard<'s>>
execute_visual(&mut self, guard: VisualGuard<'_>, p: &Proposal, record: &mut Value, hover: RunHover<'_>) -> Result<()>
semantic<'s>(&mut self, step: &'s Step, window: &StepWindow<'_>) -> Result<SemanticGuard<'s>>
execute_semantic(&mut self, guard: SemanticGuard<'_>, proposal: Option<&str>, window: &mut StepWindow<'_>,
    execute: impl FnOnce(&mut Binding, &str, &mut StepWindow<'_>) -> Result<Value>) -> Result<Value>
committed(&mut self, result: Result<&Receipt>, window: &StepWindow<'_>) -> Result<()>
```

Fresh ID `SemanticGuard::id(&self) -> &str`. Test hook `BEFORE_RUN_FINAL`. `src/run_grounding.rs:1696`, `src/authority.rs:9237`.

## Tests

Use L's `tests/rust-unit/overlays.json` for `src/authority.rs` and `src/effect.rs` in P copy `$VIEW`. Run from L with Xvfb, Chrome and GTK3.

```sh
LAB_TREE="$PWD" cargo test --locked --offline --manifest-path "$VIEW/Cargo.toml" --lib authority::lab_private_tests::r11_ -- --include-ignored --nocapture --test-threads=1
```

Also extended `r10_live_mines_flag_timing`. `tests/rust-unit/src/authority.rs:1089,5444`.

```text
r11_repeated_frame_id_cannot_be_a_successor
r11_successor_layout_must_still_match
r11_live_released_run_credit_refuses_before_motion
r11_whole_search_rejects_duplicate_outside_damage_and_one_pixel_decoy
r11_skip_table_never_proves_a_trimmed_suffix_or_
