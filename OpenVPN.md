# OpenVPN

**Full guide:** [docs/vpn-solutions/openvpn.md](https://github.com/roto1231/XCode Projects/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md)

**vpn_type:** `openvpn`

## Vendor documentation index

| Section | URL |
|---------|-----|
| Management interface | https://openvpn.net/community-docs/management-interface.html |
| Protocol | https://openvpn.net/community-docs/openvpn-protocol--overview.html |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart TB
    uvpn -->|TCP state| MGMT[management socket]
    MGMT --> OpenVPN
    uvpn --> Probes[ICMP probes]
```

```mermaid
stateDiagram-v2
    CONNECTING --> CONNECTED
    CONNECTED --> RECONNECTING
    RECONNECTING --> CONNECTED
```

---

## 1–9 Vendor sections

See repo guide: overview, install (`management` socket), CLI (`state`/`status`), lifecycle, monitoring, auth, logs, exit codes, troubleshooting.

## uvpn configuration

```json
{
  "vpn_type": "openvpn",
  "openvpn_management": "127.0.0.1:7505",
  "remote_lan_ip": "10.8.0.1",
  "remote_wan_ip": "203.0.113.1"
}
```

## uvpn verify

```bash
uvpn preflight && uvpn check && uvpn explain
```
