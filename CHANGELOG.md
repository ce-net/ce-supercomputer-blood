# Changelog

All notable changes to `ce-supercomputer-blood` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Pure Blood 0.0.26 planetary compute scheduler (`main.blood`, `src/supercomputer.blood`, tests), visual brand plates, and `ce://supercomputer` observatory UI.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `scripts/render_supercomputer_plates.py` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
