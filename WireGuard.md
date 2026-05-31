# WireGuard

**Full guide (repo):** [wireguard.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md)

**vpn_type:** `wireguard`

## Visual reference

![WireGuard topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/wireguard-architecture.png)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[wireguard adapter]
    A -->|wg show dump| WG[handshake age under 180s]
    E --> P[ICMP probes required]
    WG --> D[Diagnosis]
    P --> D
```

## Summary

`wg show <iface> dump` — latest-handshake heuristic plus LAN probes. No explicit “connected” string.

```json
{ "vpn_type": "wireguard", "wireguard_interface": "wg0", "remote_lan_ip": "10.8.0.1" }
```

## Citations

| Topic | Source |
|-------|--------|
| Protocol | [WireGuard Protocol](https://www.wireguard.com/protocol/) |
| `wg(8)` | [wg man page](https://manpages.debian.org/testing/wireguard-tools/wg.8.en.html) |

See [VPN Platform Diagrams](VPN-Platform-Diagrams)
