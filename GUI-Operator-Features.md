# GUI Operator Features

v2.0.1+ menu bar enhancements. Full doc: [gui-operator-features.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/Public/docs/v2/gui-operator-features.md)

## Popover additions

| UI element | Behavior |
|------------|----------|
| **Technical detail** | Expandable runbook for current `diagnosis` |
| **Suggested steps** | Numbered actions (same as `--explain`) |
| **Stale banner** | Orange warning if `timestamp` older than 12 min |
| **Schema v2** | Header label from `schema_version` |
| **Explain** | Terminal → `tunnel-check --explain` |
| **Preflight** | Terminal → `tunnel-check --preflight` |

## Stale detection

```mermaid
flowchart TD
    R[Read state.json] --> T{timestamp age greater than 720s?}
    T -- yes --> B[Stale banner]
    T -- no --> OK[Normal display]
```

## Related

- [Tunnel Monitor App](Tunnel-Monitor-App)
- [Diagnoses and Alerts](Diagnoses-and-Alerts)
- [Releases](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/RELEASES.md)
