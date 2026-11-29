# macOS GUI

<!-- quip -->
> 💬 **maya_ships_it:** The one with the little dot. Show me. 🟢
>
> 💬 **alex.freelance:** The right button is **Run check**. 🔘
<!-- /quip -->

Swift menu bar app reading `~/.config/uvpn/state.json`.

```bash
cd src/gui-macos/UniversalVPNMonitor
swift build -c release
.build/release/UniversalVPNMonitor
```

## Features (v1.0)

- Traffic-light status badge
- Stale-state banner (>12 min since last check)
- Statistics, logs, diagnostics disclosure groups
- **Refresh**, **Run check**, **Explain**, **Preflight**, **Adapters**

Periodic checks: [Scheduling](Scheduling) or manual `uvpn check`.

See [docs/platform-macos/gui-setup.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/platform-macos/gui-setup.md) and [macOS Install](macOS-Install).

**Not** the legacy `Tunnel Monitor.app` under `legacy/Public/mac/`.
