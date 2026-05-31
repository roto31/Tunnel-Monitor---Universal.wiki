# macOS GUI

Swift menu bar app reading `~/.config/uvpn/state.json`.

```bash
cd apps/macos/UniversalVPNMonitor
swift build -c release
.build/release/UniversalVPNMonitor
```

Run `uvpn check` periodically (manual or launchd).

See [docs/interfaces/macos-gui.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/interfaces/macos-gui.md) and [macOS Install](macOS-Install).

**Not** the legacy `Tunnel Monitor.app` under `legacy/Public/mac/`.
