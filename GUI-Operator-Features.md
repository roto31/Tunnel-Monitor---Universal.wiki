# GUI Operator Features

<!-- quip -->
> 💬 **maya_ships_it:** Show me what I get to touch.
<!-- /quip -->

uvpn v1.0 menu bar and GTK operator UX (Universal product — not legacy bash monitor).

## Linux GTK

| UI element | Behavior |
|------------|----------|
| Status / Statistics / Logs / Diagnostics tabs | Full `MonitorView` from MonitorAPI |
| **Explain** | Human-readable runbook for current diagnosis |
| **Preflight** | Dependency and config checks |
| **Adapters** | Lists registered VPN adapters |
| **Run check** | Invokes `MonitorEngine.run_check()` |

## macOS menu bar

| UI element | Behavior |
|------------|----------|
| Traffic-light badge | From `traffic_light` in state.json |
| **Stale banner** | Orange warning if `timestamp` older than 12 min |
| Statistics / Logs / Diagnostics | Disclosure groups |
| **Explain / Preflight / Adapters** | Shell to `uvpn` CLI; results in sheet |
| **Run check** | Invokes `uvpn check` |

<!-- quip -->
> 💬 **sam_is_the_noc:** Gone quiet for too long. I've had that marriage.
<!-- /quip -->

## Stale detection

```mermaid
flowchart TD
    R[Read state.json] --> T{timestamp age greater than 720s?}
    T -- yes --> B[Stale banner]
    T -- no --> OK[Normal display]
```

## Related

- [Linux GUI](Linux-GUI)
- [macOS GUI](macOS-GUI)
- [Diagnoses and Alerts](Diagnoses-and-Alerts)
- [Releases](Releases)

Legacy bash popover features: see [Tunnel Monitor App](Tunnel-Monitor-App) under Legacy section.
