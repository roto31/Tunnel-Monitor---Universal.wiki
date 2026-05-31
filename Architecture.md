# Architecture

uvpn uses a **layered, adapter-based** design. All interfaces share one Python `MonitorEngine`.

Full documentation with Mermaid diagrams:

**[docs/architecture.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture.md)**

## Layers

```mermaid
flowchart TB
    subgraph IF[Interfaces]
        CLI[CLI]
        TUI[TUI]
        LGUI[Linux GTK]
        MGUI[macOS Swift]
    end
    subgraph CORE[Python core]
        ENG[MonitorEngine]
        PROB[Universal probes]
        DIAG[Diagnosis]
        ST[state.json]
    end
    subgraph AD[Adapters]
        OV[OpenVPN]
        WG[WireGuard]
        IP[IPsec]
        CISCO[AnyConnect]
        GEN[Generic]
    end
    CLI --> ENG
    TUI --> ENG
    LGUI --> ENG
    MGUI --> ST
    ENG --> PROB
    ENG --> AD
    ENG --> DIAG
    ENG --> ST
```

## Rules

1. **GUIs never implement probes** — they read `~/.config/uvpn/state.json` or invoke `uvpn check`.
2. **Adapters never raise** — they return `AdapterStatus`; the engine always completes a cycle.
3. **Universal probes always run** — ICMP to remote LAN/WAN, DDNS drift, local internet check.

## Repository layout

| Path | Role |
|------|------|
| `uvpn/` | Python package |
| `scripts/` | `uvpn`, `uvpn-tui` |
| `apps/` | Linux + macOS GUIs |
| `docs/` | Architecture, research, guides |
| `legacy/` | Archived bash monitor |

## Extensibility

Register new adapters in `uvpn/adapters/registry.py`. Each adapter requires cited vendor documentation in [VPN Research](VPN-Research).
