# Unit TMP2

**TMP2 — Chrome launch fails (`socket_path_too_long`) when TMPDIR is a long private path, as clean harnesses use**

Integrated: round 1 · product 42c827c · lab bcda67b

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-15 | r0 | FIX | sol-read | [[r0|Run-2026-12-15-TMP2-r0]] |
| 2026-12-16 | r1 | KEEP | sol-read | [[r1|Run-2026-12-16-TMP2-r1]] |

## Handoff report (excerpt)

# TMP2 handoff

## What landed

- Product `42c827c043069a3964bfc8f58a8683507a582f0b` (`<local-path>`) merges `sp/dv9-TMP2-p` `1572e15116ad180e0d2c989448b1428cc5f3ff4d`. `src/environment.rs`, `standpoint/cli.py`, `standpoint/coordinator.py`, `docs/RUNBOOK.md:7`. [Commits]
- Lab `bcda67b2c0912c5e43f693bc350fad0a8ce2dec7` (`<local-path>`, `docs/LOG.md:174`) records `accept`. Parent `64e1d48383570abb4d45d990854b4aee62d73ce0` merges `sp/dv9-TMP2-l` `b763507b84abcdad1f840acefc287dc0e20d3eed` (`tests/test_bound_control.py`). [Commits]
- New public APIs and schema IDs are AUSENTE. `standpoint.control.reply/v1` uses `contracts/control-v2.schema.json#/$defs/Reply` (`:520`, `:554`). If fallback fails, `standpoint_session_open` returns `LAUNCH_FAILED` with `error_detail.stage=browser_launch`, `reason=socket_path_too_long` plus paths and limit in `error_detail.next_action`. `control-receipt.json` `open_attempt` adds `code`, `rc` and `outcome=refused` on proved rollback. `standpoint/coordinator.py:675`, `:717`, `:1558`.

## Decisions and deviations

- Size `.org.chromium.Chromium.XXXXXX/SingletonSocket` and try `standpoint-chrome-<8hex>` then `c-<8hex>` under validated `TMPDIR`. If neither fits, try `$XDG_RUNTIME_DIR/sp-<8hex>` then `<tmp-path>` [CITED]. Unusable `TMPDIR` yields `tmpdir_unusable`. `src/environment.rs:1437`, `:1489` and `src/ipc.rs:121`. [Brief]
- Neon added both Python files to carry runtime and refusal detail through MCP. [Round zero review] · [Final review]

## Seams and hooks

- `chrome_temporary_directory(configured: &Path, runtime: Option<&Path>, fallback: &Path) -> Result<(PathBuf, fs::File)>` returns path and directory FD. `Owned::open_profile_until(&mut self, p: &mut crate::profile::Candidate, lease: Option<fs::File>, desktop: Option<&Path>, cdp: bool, observer: &mut Option<crate::cdp::ProfilePort>, entry: Option<(&str, Option<&str>)>, startup: ProfileStartup) -> Result<(X, Witness, Value)>` sets Chrome `TMPDIR`, keeps `profile_tmp` and reports `chrome_tmpdir` (`src/environment.rs:3669`, `:3759`, `:3787`). `open_browser(allocation, launch)` persists `allocation.json` → `session.chrome_tmpdir` (`standpoint/coordinator.py:688`, `:698`).
- `_owned_host(run_dir, *, runtime=None, display_reservation=None, evidence=None, vm_viewer=None, sock=None, temp_root=None)` forwards nonempty `XDG_RUNTIME_DIR` before `env.update(vm_env)` (`standpoint/cli.py:1809`). `browser_open_stage(mut error: Fault, stage: &str, exit_status: Option<i32>) -> Fault` adds native JSON `detail`. `_browser_open_failure(allocation, launch, error)` maps nonempty text to `next_action` (`src/environment.rs:1414` and `standpoint/coordinator.py:717`).

## Tests added

- `src/environment.rs:4633`, `:4688`, `:4713` add `chrome_temporary_directory_selects_short_trusted_root`, `chrome_temporary_directory_refuses_untrusted_short_roots` and `chrome_temporary_directory_never_reuses_existing_candidate`.
- `tests/test
