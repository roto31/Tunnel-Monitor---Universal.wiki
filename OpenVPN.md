# OpenVPN

**Full guide (repo):** [openvpn.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md)

**vpn_type:** `openvpn`

Incorporated material: OpenVPN management interface specification (reworded).

## Diagrams

```mermaid
flowchart TB
    uvpn -->|TCP state| MGMT[management socket]
    MGMT --> OpenVPN
    uvpn --> Probes
```

## Summary

Management socket commands (`state`, `status`, `log`). State machine: CONNECTING → CONNECTED → RECONNECTING. Enable `management 127.0.0.1:7505` in profile.

```json
{ "vpn_type": "openvpn", "openvpn_management": "127.0.0.1:7505", "remote_lan_ip": "10.8.0.1" }
```
