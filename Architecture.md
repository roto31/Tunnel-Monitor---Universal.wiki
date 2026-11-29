> **Canonical source:** [docs/wiki/Architecture.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/wiki/Architecture.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# Architecture

<!-- quip -->
> ☕ **Chapter 12 of 18: Layers**
>
> **Maya:** Explain the layers. All of them. Don't rush to the bottom.
>
> **Alex:** Interfaces on top, then the API, the engine and the adapters.
>
> *Alex explained for nine minutes, in perfect order, and got braver with each one. Maya's coffee went cold. Jordan forgot he had any.*
>
> **Alex:** Am I going on too long?
>
> **Maya:** If you stop now I'll never forgive you.
>
> *Halfway through the adapters, Jordan excused himself. He came back with water still on his collar and sat down with enormous care.*
>
> **Maya:** Better?
>
> **Jordan:** Temporarily.
>
> [← Previous](Fortinet-FortiClient) · **[Next chapter →](IPsec-IKEv2)**
<!-- /quip -->

uvpn uses a **layered, adapter-based** design. All interfaces share one Python `MonitorEngine` via **MonitorAPI**.

Full documentation with Mermaid diagrams:

**[system-design.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/system-design.md)** · **[VPN platform diagrams](VPN-Platform-Diagrams)**

## Layers

```mermaid
flowchart TB
    subgraph IF[Interfaces]
        CLI[CLI]
        TUI[TUI]
        LGUI[Linux GTK]
        MGUI[macOS Swift]
        SD[statusd optional]
    end
    subgraph API[MonitorAPI]
        MV[MonitorView]
    end
    subgraph CORE[Python core]
        ENG[MonitorEngine]
        PROB[Universal probes]
        DIAG[Diagnosis]
        ST[state.json]
        RED[PublicStatusDTO]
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
    ST --> RED
    RED --> SD
    API --> ENG
    ENG --> PROB
    ENG --> AD
    ENG --> DIAG
    ENG --> ST
```

## Status portal (optional, v1.1)

```mermaid
flowchart LR
    CHECK[uvpn check timer] --> ST[state.json]
    ST --> RED[PublicStatusDTO DLP]
    RED --> SD[uvpn-statusd TLS]
    SD --> PHONE[Private overlay client]
    SD -.->|never| CHECK
```

NIST-aligned design: [Security-NIST-Architecture](Security-NIST-Architecture) · Install: [Status-Portal](Status-Portal)

## Rules

1. **GUIs invoke MonitorAPI or read `state.json`** — no embedded probe logic in Swift/GTK.
2. **Adapters never raise** — they return `AdapterStatus`; the engine always completes a cycle.
3. **Universal probes always run** — ICMP to remote LAN/WAN, DDNS drift, local internet check.
4. **Status portal is read-only** — Bearer auth, DLP redaction, no remote `check`. See [Security](Security) and [Status Portal](Status-Portal).

## Repository layout

| Path | Role |
|------|------|
| `src/uvpn/` | Python package (core, security, statusd) |
| `src/deploy/` | systemd, LaunchAgent, `uvpn-statusd` unit |
| `docs/security/` | NIST portal architecture, threat model, verification |
| `docs/architecture/` | System design, platform diagrams |
| `legacy/` | Archived bash monitor |

## Extensibility

Register new adapters in `uvpn/adapters/registry.py`. See [Plugin Development Guide](Plugin-Development-Guide) and [Adapter Version Matrix](Adapter-Version-Matrix).
