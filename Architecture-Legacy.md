# Legacy Architecture

<!-- quip -->
> 💬 **sam_is_the_noc:** The older model. Still knows a few moves.
<!-- /quip -->

> Archived bash **tunnel-monitor-core v2**. Universal product: [Architecture](Architecture).

See:

- [legacy/vendor/core/CONTRACT.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/legacy/vendor/core/CONTRACT.md)
- [Signal flow (legacy Mermaid)](Signal-Flow-and-Architecture)
- [Core Engine](Core-Engine)

## Layout

| Path | Role |
|------|------|
| `legacy/vendor/core/` | Bash engine |
| `legacy/adapters/` | UniFi, generic Linux gateway, LAN clients |
| `legacy/Public/mac` | macOS LaunchDaemon + Tunnel Monitor.app |

Do not extend for new Universal features — use uvpn adapters instead.
