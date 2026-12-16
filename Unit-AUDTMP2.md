# Unit AUDTMP2

**AUDTMP2 — fix the confirmed findings of the independent audits of TMP2**

Integrated: round 3 · product 8e0a44b · lab e09fafb

| Day | Round | Verdict | Writer | Run page |
|---|---|---|---|---|
| 2026-12-16 | r0 | NOCOMMIT | sol-read | [[r0|Run-2026-12-16-AUDTMP2-r0]] |
| 2026-12-16 | r1 | FIX | sol-read | [[r1|Run-2026-12-16-AUDTMP2-r1]] |
| 2026-12-16 | r2 | FIX | sol-read | [[r2|Run-2026-12-16-AUDTMP2-r2]] |
| 2026-12-16 | r3 | KEEP | sol-read | [[r3|Run-2026-12-16-AUDTMP2-r3]] |

## Handoff report (excerpt)

# AUDTMP2 handoff

## 1. What landed

- Product `8e0a44b70949c899976dd6827cbded33249d415f` merges `3826b1c77353336a87d0084aa1210b00dce2308e`. `src/environment.rs`, `standpoint/coordinator.py`, `<local-path>`
- Lab `e09fafb66733eac1a2dc865b35afa8dbacfe52b2` logs `accept` (`docs/LOG.md:185`). Parent `85a5091a2a8d52826b7c6e5956aa37f26f9feaee` merges `dbaf730d679847fa0b86f204151f46e916e27691`. `tests/test_bound_control.py`, `<local-path>`
- New public types, signatures, traits and schema IDs AUSENTE. `browser_open_stage` carries `browser_launch` detail and `cause`. `_browser_open_failure(allocation, launch, error)` exposes `error_detail.next_action`. `src/environment.rs:1421`, `standpoint/coordinator.py:716`, `contracts/control-v2.schema.json#/$defs/Reply`

| Result | Receipt | `tests/test_bound_control.py` |
|---|---|---|
| `OK` → `CLOSED` | `allocation.json` records `session.chrome_tmpdir`. | :3844 |
| `LAUNCH_FAILED` | Proved `socket_path_too_long` or `runtime` (`EMFILE`), `open_attempt.outcome=refused`. | :3900, :3960 |
| `CLEANUP_UNPROVED` | `staging_replaced` without `rollback_proved`, `cleanup-1.json` with `open_attempt.outcome=UNCERTAIN_OUTCOME`. | :3937 |

Settled cases record `owned_objects_absent=true` in `control-receipt.json`.

Round records `<campaign-path>`.

## 2. Decisions and deviations

- F1 keeps root details and the last non-length fault. `staging_parent_unproved`, `staging_replaced` and `STAGING_CLEANUP_UNPROVED` stop fallback. `src/environment.rs:1582`, `r3/review.md`
- F2 gates `mkdirat` with parent fd `fstat` after `openat2`. `PrivateParent::Runtime` requires caller-owned `0700` [CITED]. `Temporary` allows root/caller ownership and group/world write only for root-owned sticky parents. Both reject setgid. `src/environment.rs:1458`, `:1642`
- GLM m1 drops vacuous mock checks. m2 maps empty `XDG_RUNTIME_DIR` to `<unset>`. `tests/test_bound_control.py:3900`, `src/environment.rs:1555`, `:4893`

## 3. Seams and hooks in `src/environment.rs`

- `chrome_temporary_directory(configured: &Path, runtime: Option<&Path>, fallback: &Path) -> Result<(PathBuf, fs::File)>` tries `standpoint-chrome-`/`c-` in `TMPDIR`, then `sp-` in private `XDG_RUNTIME_DIR` or trusted `<tmp-path>`. `:1550`, `:3943`
- `create_private_socket_directory(root: &Path, prefix: &str, socket_suffix: &Path, parent_policy: PrivateParent) -> Result<(PathBuf, fs::File)>` calls `create_private_directory_under(path: &Path, parent_policy: PrivateParent) -> Result<fs::File>`. `rollback_private_directory(parent: &OwnedFd, name: &std::ffi::OsStr, created: &fd::Stat) -> Result<()>` checks device/inode before unlink. `:1511`, `:1642`, `:1728`
- `Owned::allocate_bus_socket(&mut self) -> Result<PathBuf>`. Both paths save `STAGING_CLEANUP_UNPROVED` (`staging_cleanup_unproved`) in `external_tmp_cleanup_error: Option<Fault>`. `Owned::secrets_route(&mut self, upstream: &str, display: &str, auth: &Path, deadline: Instant
