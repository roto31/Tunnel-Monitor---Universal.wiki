# WireGuard

**Full guide (repo):** [wireguard.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md)

**vpn_type:** `wireguard`

Incorporated material: wireguard-tools manual + protocol overview (reworded).

## Diagrams

```mermaid
flowchart LR
    wg0 -->|UDP| Peer
    uvpn -->|wg show dump| wg0
```

## Summary

Parse `wg show <iface> dump` for handshake age and rx/tx. uvpn uses 180s handshake heuristic + LAN probes.

```json
{ "vpn_type": "wireguard", "wireguard_interface": "wg0", "remote_lan_ip": "10.8.0.1" }
```
