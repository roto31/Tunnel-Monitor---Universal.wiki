# Architecture

uvpn uses a **layered, adapter-based** design. All interfaces share one Python `MonitorEngine` via **MonitorAPI**.

Full documentation with Mermaid diagrams:

**[docs/architecture/system-design.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/system-design.md)**

## Layers

```mermaid
flowchart TB
    subgraph IF[Interfaces]
        CLI[CLI]
        TUI[TUI]
        LGUI[Linux GTK]
        MGUI[macOS Swift]
    end
    subgraph API[MonitorAPI]
        MV[MonitorView]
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
        ENT[Forti GP Pulse]
        GEN[Generic]
    end
    CLI --> API
    TUI --> API
    LGUI --> API
    MGUI --> ST
    API --> ENG
    ENG --> PROB
    ENG --> AD
    ENG --> DIAG
    ENG --> ST
```

## Rules

1. **GUIs invoke MonitorAPI or read `state.json`** — no embedded probe logic in Swift/GTK.
2. **Adapters never raise** — they return `AdapterStatus`; the engine always completes a cycle.
3. **Universal probes always run** — ICMP to remote LAN/WAN, DDNS drift, local internet check.

## Repository layout

| Path | Role |
|------|------|
| `src/uvpn/` | Python package |
| `src/cli/`, `scripts/` | CLI wrappers |
| `src/gui-linux/`, `src/gui-macos/` | Native GUIs |
| `src/deploy/` | systemd + LaunchAgent |
| `docs/` | Architecture, research, guides |
| `legacy/` | Archived bash monitor |

## Extensibility

Register new adapters in `uvpn/adapters/registry.py`. See [Plugin Development Guide](Plugin-Development-Guide) and [Adapter Version Matrix](Adapter-Version-Matrix).
