# Changelog

## v2.1.0 (2026-04-12)
- Improved delta-sync performance on large directories
- Fixed memory leak in inotify watcher on long-running sessions
- AES key rotation now happens every 24h instead of per-session
- Reduced idle CPU usage from ~0.3% to ~0.05%

## v2.0.3 (2026-03-01)
- Bugfix: daemon failed to restart after system suspend/resume
- Fixed inotify watch limit handling on systems with low fs.inotify.max_user_watches

## v2.0.0 (2026-01-15)
- Rewrote sync engine in C for lower overhead
- Added S3-compatible backend support
- systemd service unit added

## v1.0.0 (2025-11-20)
- Initial public release
