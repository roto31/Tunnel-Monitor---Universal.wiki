# Universal VPN Monitor (uvpn)

The **true Universal product** is the Python **`universal-vpn-monitor/`** tree — not the legacy bash `Public/` stack.

## What changed

| Before (incorrect) | Now (correct) |
|--------------------|---------------|
| "Universal" = bash core + UniFi adapters renamed | **uvpn** = Python engine + VPN plugin adapters |
| Single macOS SwiftBar app only | CLI + TUI + Linux GTK + macOS Swift — **same engine** |
| Ping-only site-specific | Protocol adapters + universal probes |

## Quick start

```bash
cd universal-vpn-monitor
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
uvpn init-config
uvpn check
```

## Documentation (repo)

- [Architecture](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/universal-vpn-monitor/docs/architecture.md)
- [VPN platform research](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/universal-vpn-monitor/docs/research/vpn-platforms.md)
- [UNIVERSAL.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/UNIVERSAL.md)

## Legacy pages

Wiki pages for UniFi/bash monitor remain under **Deploy** / **Operate** — use only if you run the legacy stack.
