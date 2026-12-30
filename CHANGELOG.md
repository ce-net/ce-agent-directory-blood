# Changelog

All notable changes to `ce-agent-directory-blood` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Pure Blood 0.0.26 agent & capability directory cell (`main.blood`, `src/directory.blood`, tests) and `ce://agent-directory` web UI.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `scripts/refresh_catalog.py` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
