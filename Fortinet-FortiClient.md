# Fortinet FortiClient

**Full guide (repo):** [fortinet-forticlient.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md)

**vpn_type:** `fortinet` | **Pinned:** FortiClient 7.4.x

## Visual reference

![FortiClient topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/fortinet-architecture.png)

## Diagrams

```mermaid
flowchart LR
    E[MonitorEngine] --> A[fortinet adapter]
    A -->|Linux| L[forticlient vpn status]
    A -->|Windows| W[FortiVPN --cli --status]
    L --> PARSE[Fixture parser 7.x]
    W --> PARSE
    E --> P[ICMP probes]
    PARSE --> D[Diagnosis]
    P --> D
```

## Summary

Linux: `forticlient vpn status`. Windows: `FortiVPN.exe --cli --status`. EMS pushes profiles; uvpn reads status only.

```json
{ "vpn_type": "fortinet", "fortinet_binary": "/opt/forticlient/fortivpn" }
```

## Citations

| Topic | Source |
|-------|--------|
| Linux CLI | [FortiClient 7.4.7 Linux CLI](https://docs.fortinet.com/document/forticlient/7.4.7/administration-guide/41299/forticlient-linux-cli-commands) |
| Windows CLI | [FortiClient 7.4.7 Windows CLI](https://docs.fortinet.com/document/forticlient/7.4.7/administration-guide/95591/forticlient-windows-cli-commands) |

See [Adapter Version Matrix](Adapter-Version-Matrix) · [VPN Platform Diagrams](VPN-Platform-Diagrams)
