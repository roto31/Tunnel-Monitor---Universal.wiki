# WireGuard

**Full guide:** [docs/vpn-solutions/wireguard.md](https://github.com/roto1231/XCode Projects/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md)

**vpn_type:** `wireguard`

## Vendor documentation index

| Section | URL |
|---------|-----|
| Protocol | https://www.wireguard.com/protocol/ |
| wg(8) | https://manpages.debian.org/bookworm/wireguard-tools/wg.8.en.html |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart LR
    wg0 -->|UDP| Peer[Remote peer]
    uvpn -->|wg show dump| wg0
    uvpn --> Probes[LAN ping]
```

---

## 1–9 Vendor sections

See repo guide: `wg show dump`, handshake age, interface setup via `wg-quick`.

## uvpn configuration

```json
{
  "vpn_type": "wireguard",
  "wireguard_interface": "wg0",
  "remote_lan_ip": "10.8.0.1",
  "remote_wan_ip": "203.0.113.5"
}
```

## uvpn verify

```bash
wg show wg0 dump && uvpn check
```
