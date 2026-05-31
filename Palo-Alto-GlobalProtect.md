# Palo Alto GlobalProtect

**Full guide (repo):** [palo-alto-globalprotect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md)

**vpn_type:** `globalprotect` | **Pinned:** GP 6.x

## Visual reference

![GlobalProtect topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/globalprotect-architecture.svg)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[globalprotect adapter]
    A -->|macOS default| GPCTL[gpctl show status]
    A -->|Linux 6.x| GPCMD[globalprotect show --status]
    GPCTL --> PARSER[Fixture parser]
    GPCMD --> PARSER
    E --> PR[ICMP probes]
    PARSER --> D[Diagnosis]
    PR --> D
```

## Summary

Default uvpn: `gpctl show status`. Linux 6.x may use `globalprotect show --status` — set `globalprotect_binary`. Portal policy controls always-on vs on-demand and split tunnel.

```json
{ "vpn_type": "globalprotect", "globalprotect_binary": ".../gpctl" }
```

## Citations

| Topic | Source |
|-------|--------|
| Linux CLI | [Use GlobalProtect for Linux 6.3](https://docs.paloaltonetworks.com/globalprotect/user-guide/6-3/globalprotect-app-for-linux/use-the-globalprotect-app-for-linux) |
| Administration | [GlobalProtect overview](https://docs.paloaltonetworks.com/globalprotect/administration/globalprotect-overview) |

See [Adapter Version Matrix](Adapter-Version-Matrix) · [VPN Platform Diagrams](VPN-Platform-Diagrams)
