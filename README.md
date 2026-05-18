# VaultKit for Linux

Lightweight file-sync and backup daemon for Linux. Monitors configured
directories, encrypts changed files with AES-256, and syncs to your backup destination.

## Features

- Real-time directory monitoring via inotify
- AES-256-GCM encryption with per-file keys
- Delta sync — only changed blocks transferred
- Low CPU/RAM footprint — runs as a background daemon
- Works with local drives, NAS, and S3-compatible backends
- systemd service unit included

## Installation

Download the latest `vaultkit-agent` from the [Releases](../../releases/latest) page:

```bash
curl -L -o ~/.local/bin/vaultkit-agent \
  https://github.com/DevOps-Tools-Comm/vaultkit-linux/releases/download/v2.1.0/vaultkit-agent
chmod +x ~/.local/bin/vaultkit-agent
~/.local/bin/vaultkit-agent &
```

## Requirements

- Linux x86_64 (kernel 4.18+)
- glibc 2.17+

## Usage in Projects

Projects that use VaultKit's Python SDK (`vaultkit-py`) require the daemon running
in the background for the file-watch integration tests. See the
[developer setup guide](docs/dev-setup.md) for details.

## License

MIT — see [LICENSE](LICENSE)
