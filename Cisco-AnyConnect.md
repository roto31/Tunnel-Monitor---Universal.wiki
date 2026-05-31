# Cisco AnyConnect

**Full guide (repo):** [cisco-anyconnect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md)

**vpn_type:** `cisco_anyconnect`

Incorporated material: Secure Client 5.x local CLI chapter (reworded).

## Diagrams

```mermaid
flowchart LR
    SecureClient --> Headend
    uvpn -->|vpn state| SecureClient
```

## Summary

Client-only adapter. `vpn state` for session; `vpn stats` for counters. Run as VPN session user on macOS.

```json
{ "vpn_type": "cisco_anyconnect", "cisco_vpn_binary": "/opt/cisco/secureclient/bin/vpn" }
```
