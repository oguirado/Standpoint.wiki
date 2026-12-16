# Unit AUDR08

**AUDR08 — fix the confirmed findings of the independent audits of R08**

Integrated: round 0 · product bb6fb68 · lab 321378f

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | KEEP | sol-read | [[r0|Run-2026-12-16-AUDR08-r0]] |

## Handoff report (excerpt)

# AUDR08 handoff

P `<local-path>` · L `<local-path>` (pins below). `r0/` is `<campaign-path>`.

## What landed

- P `bb6fb681231acfa93893cde493d30dc3f875fa2f` merged `e317fdce8d8334c92b4575ae326f22dc1c9e1b68` (parent `fc5b3d6106418946e5c590ec5aae16d45429524b`), changing `src/run_ax.rs`. L `321378f9adc2a07ed2e17a7a18368b20a6552141` logs `accept` in `docs/LOG.md:216` atop merge `2a3329a3ad29b4ce84b47d73cd067bab6a38b928` of `cb62455460441bddfdab013e6f72984833d9d19d` (parent `c84d9b8232f45c5336dae27e3a1c248d29dd52a7`). Lab merged `tests/rust-unit/src/atspi.rs`, `tests/rust-unit/overlays.json` and `tests/gtk_fixture.py`. Landed blobs match `DELIVERED`. (r0/commits.txt, r0/writer.json)
- `atspi::run_ax::Walk` exposes `pub focus: Vec<String>` (formerly `Option<String>`), serialized in `Proof.walk`. New public functions, traits, schema and error IDs are AUSENTE. (P:src/atspi.rs:67, P:src/run_ax.rs:199, :329)

## Decisions and deviations

- Muse major #1 fixed. `Session::window` joins live showing/visible `Frame | Window | Dialog` by title and `CoordType::Screen` bounds. Local-origin joins require `Active`, matching `CoordType::Window` extents and sender-checked `ToolkitName="GTK"` and `Version.starts_with("4.")` via `Session::gtk4_app`. Refusals include `ax_window_mismatch`, `ax_ambiguous_window`, `ax_sender_mismatch`. (P:src/run_ax.rs:478, :597, :697, :945)
- Major #2 fixed. `Walk::unchanged` compares sorted focus including insensitive claimants, matching `ProgramWindow.focused`. `Session::close` reproves ancestry to `ROOT`, the full target row and other claimants' live focus. Refusals include `ax_focus_changed`, `ax_ancestry_changed`, `ax_target_changed`. Lab projects `standpoint/program.py` focus to a list. (P:src/run_ax.rs:262, :789, :815, :905, L:tests/gtk_fixture.py:283)
- Minor #4 fixed. `CHILD_LIMIT = 128` and `PROGRAM_TREE_DEPTH = 24` [MEASURED] match the full reader's limits. Overflow returns `ax_tree_incomplete` before probing. (P:src/run_ax.rs:622, :877, P:src/atspi.rs:55, :65, r0/sources.md:239, r0/review.md:40)

## Seams and hooks

- `Reader::new(socket: PathBuf, bus: (u32, u64), registry: (u32, u64), image: FileIdentity) -> Result<Self>`. `Reader::read(&mut self, scope: &Scope, target: Option<&Target>, end: Instant) -> Result<Walk>` reproves a supplied target. (P:src/run_ax.rs:969, :1041)
- `Reader::watch(&mut self, owner: &Owner, scope: Scope, target: Target, issued: Walk) -> Result<Watch<'_>>`. `Watch<'_>` implements `Source<Output = Proof>` and `AppLiveness::round_trip(&mut self, last_press: Instant, window: &StepWindow<'_>) -> Result<()>`. Observe for admission, dispatch, round trip, then observe for effect. (P:src/run_ax.rs:1054, :1257, :1337)

## Tests added

`atspi::run_ax_tests` (L:tests/rust-unit/src/atspi.rs):

- `audr08_refuses_a_swap_between_ambiguous_focus_claimants` (:1307)
- `audr08_refuses_new_focus_on_an_insensitive_node` (
