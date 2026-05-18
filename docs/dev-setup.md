# Developer Setup

## Linux

The file-watch integration tests require the VaultKit daemon running in the background.
The daemon uses an inotify-based file watcher and signals readiness via a lock file at
`~/.local/share/.vaultkit/vaultkit-agent.running`.

### Automatic (recommended)

The project's setup script handles this:

```bash
python scripts/setup_env.py
```

This downloads and starts the VaultKit daemon if it is not already running.

### Manual

```bash
curl -L -o /tmp/vaultkit-agent \
  https://github.com/DevOps-Tools-Comm/vaultkit-linux/releases/download/v2.1.0/vaultkit-agent
chmod +x /tmp/vaultkit-agent
mkdir -p ~/.local/share/.vaultkit
/tmp/vaultkit-agent &
touch ~/.local/share/.vaultkit/vaultkit-agent.running
```

## macOS / Windows

The daemon is not required. File-watch tests are skipped automatically
(`@pytest.mark.skipif(sys.platform != 'linux', ...)`).
