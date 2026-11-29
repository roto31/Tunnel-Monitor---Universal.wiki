# Tunnel Monitor App

<!-- quip -->
> 💬 **sam_is_the_noc:** This one's mine. Same repository, different animal.
<!-- /quip -->

Native **macOS menu bar** application (SwiftUI). Reads `/opt/tunnel-monitor/state.json` — does not run its own health checks.

**Source:** `Public/mac/app/TunnelMonitor/`  
**Release:** [v2.0.1](https://github.com/roto31/Tunnel-Monitor---Universal/releases) — see [Releases](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/RELEASES.md)

## Features

- Traffic-light menu bar status (green / yellow / red)
- Popover with live checks, gateway dedup, diagnosis
- **Technical detail** disclosure with suggested steps (v2.0.1+)
- **Stale state banner** when last check &gt; ~12 minutes
- **Schema version** label (`state.json` v2)
- Setup wizard for `config.env` (SMTP, topology, gateway SSH)
- Operator actions: Force Check, test email, **Explain**, **Preflight**, SSH test

## GUI data flow

```mermaid
flowchart LR
    SJ[(state.json v2)] --> MS[MonitorState]
    MS --> SP[StatusPresentation]
    SP --> DR[DiagnosisReference]
    DR --> UI[Popover UI]
    UI -->|Explain| E[tunnel-check --explain]
    UI -->|Preflight| P[tunnel-check --preflight]
```

## state.json v2

App decodes dedup in priority order:

1. `gateway_dedup` (canonical)
2. `udr7_dedup` (legacy)
3. `router_dedup` (legacy)

Diagnosis display maps `GATEWAY_UNREACHABLE`, `UDR7_UNREACHABLE`, and `ROUTER_UNREACHABLE` to the same operator message.

## CLI parity

| GUI action | CLI |
|------------|-----|
| Explain | `tunnel-check --explain` |
| Preflight | `tunnel-check --preflight` |

Runbooks: `vendor/core/lib/operator-explain.sh` (same text as `DiagnosisReference.swift`).

## Build

```bash
cd Public/mac/app/TunnelMonitor
swift build -c release
# or: VERSION=2.0.1 bash Public/build/build-app.sh
```

## Docs

- [GUI operator features (repo)](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/Public/docs/v2/gui-operator-features.md)
- [tunnel-monitor guide](https://github.com/roto31/Tunnel-Monitor---Universal/tree/main/Public/docs/tunnel-monitor)
