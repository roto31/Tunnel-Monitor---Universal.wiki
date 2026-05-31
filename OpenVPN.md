# OpenVPN

**Full guide (repo):** [openvpn.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md)

**vpn_type:** `openvpn`

## Visual reference

![OpenVPN topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/openvpn-architecture.svg)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[openvpn adapter]
    A -->|openvpn_management| MGMT[management socket state]
    E --> P[ICMP probes]
    MGMT --> D[Diagnosis]
    P --> D
```

## Summary

Management socket commands (`state`, `status`, `log`). State machine: CONNECTING → CONNECTED → RECONNECTING. Enable `management 127.0.0.1:7505` in profile.

```json
{ "vpn_type": "openvpn", "openvpn_management": "127.0.0.1:7505", "remote_lan_ip": "10.8.0.1" }
```

## Citations

| Topic | Source |
|-------|--------|
| Management interface | [OpenVPN Management Interface](https://openvpn.net/community-docs/management-interface.html) |
| Protocol detail | [management-notes.txt](https://github.com/OpenVPN/openvpn/blob/master/doc/management-notes.txt) |

See [VPN Platform Diagrams](VPN-Platform-Diagrams)
