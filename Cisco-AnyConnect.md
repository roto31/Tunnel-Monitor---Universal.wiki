# Cisco AnyConnect / Secure Client

**Full guide (repo):** [cisco-anyconnect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md)

**vpn_type:** `cisco_anyconnect` | **Pinned:** Secure Client 5.x

## Visual reference

![Secure Client topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/cisco-architecture.png)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[cisco_anyconnect adapter]
    A --> STATE[vpn state]
    E --> P[ICMP probes]
    STATE --> D[Diagnosis]
    P --> D
```

## Summary

`vpn state` (and optional `vpn stats`) on `/opt/cisco/secureclient/bin/vpn`. Endpoint SSL VPN only—not ASA site-to-site appliance monitoring.

```json
{ "vpn_type": "cisco_anyconnect", "cisco_vpn_binary": "/opt/cisco/secureclient/bin/vpn" }
```

## Citations

| Topic | Source |
|-------|--------|
| Local CLI | [Secure Client 5 — CLI commands](https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/admin/guide/b-cisco-secure-client-admin-guide-5-0/customize-localize-anyconnect.html) |

See [VPN Platform Diagrams](VPN-Platform-Diagrams)
