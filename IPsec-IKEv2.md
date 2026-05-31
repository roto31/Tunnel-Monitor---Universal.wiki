# IPsec / IKEv2

**Full guide (repo):** [ipsec-ikev2.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md)

**vpn_type:** `ipsec` or `ikev2`

## Visual reference

![strongSwan topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/ipsec-architecture.svg)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[ipsec adapter]
    A -->|preferred| SW[swanctl --list-sas]
    SW --> PARSE[ESTABLISHED + INSTALLED]
    E --> P[ICMP probes]
    PARSE --> D[Diagnosis]
    P --> D
```

## Summary

`swanctl --list-sas` for CHILD SA presence. IKEv2 per RFC 7296; ESP per RFC 4301. Probes still required.

```json
{ "vpn_type": "ipsec", "ipsec_tool": "swanctl", "remote_lan_ip": "192.168.100.1" }
```

## Citations

| Topic | Source |
|-------|--------|
| swanctl | [strongSwan swanctl](https://docs.strongswan.org/docs/5.9/swanctl/swanctl.html) |
| IKEv2 | [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) |

See [VPN Platform Diagrams](VPN-Platform-Diagrams)
