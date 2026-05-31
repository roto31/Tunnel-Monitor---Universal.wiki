# VPN platform diagrams

Mermaid diagrams mirroring vendor documentation structure. Full diagrams live in repo guides under [docs/vpn-solutions/](https://github.com/roto1231/Tunnel-Monitor---Universal/tree/main/docs/vpn-solutions).

## Diagram types (every platform)

| Diagram | Source |
|---------|--------|
| Product architecture | Vendor admin / user guide topology |
| Connection lifecycle | Vendor session states |
| uvpn monitoring flow | uvpn adapter + universal probes |

## Platform index

| Platform | Wiki | Repo (full diagrams) |
|----------|------|----------------------|
| OpenVPN | [OpenVPN](OpenVPN) | [openvpn.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md) |
| WireGuard | [WireGuard](WireGuard) | [wireguard.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md) |
| IPsec/IKEv2 | [IPsec IKEv2](IPsec-IKEv2) | [ipsec-ikev2.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md) |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) | [cisco-anyconnect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md) |
| FortiClient | [Fortinet](Fortinet-FortiClient) | [fortinet-forticlient.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md) |
| GlobalProtect | [GlobalProtect](Palo-Alto-GlobalProtect) | [palo-alto-globalprotect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md) |
| Pulse/Ivanti | [Pulse Ivanti](Pulse-Ivanti) | [pulse-ivanti.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md) |

## Enterprise comparison

```mermaid
flowchart TB
    subgraph uvpn [uvpn MonitorEngine]
        E[Engine]
        P[Universal probes]
    end
    subgraph adapters [Vendor CLI adapters]
        F[fortinet]
        G[globalprotect]
        PU[pulse]
        C[cisco_anyconnect]
    end
    E --> F
    E --> G
    E --> PU
    E --> C
    E --> P
    F --> D[Diagnosis + state.json]
    G --> D
    PU --> D
    C --> D
    P --> D
```
