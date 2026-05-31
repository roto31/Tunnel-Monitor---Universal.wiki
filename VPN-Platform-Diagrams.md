# VPN platform diagrams

Mermaid diagrams and visual assets mirroring incorporated vendor documentation structure. Full guides: [docs/vpn-solutions/](https://github.com/roto1231/Tunnel-Monitor---Universal/tree/main/docs/vpn-solutions).

**Visual assets (PNG + SVG source):** [docs/vpn-solutions/assets/](https://github.com/roto1231/Tunnel-Monitor---Universal/tree/main/docs/vpn-solutions/assets) — original uvpn-authored topology illustrations (PNG embedded; SVG for editing).

## Diagram types (every platform)

| Diagram | Purpose |
|---------|---------|
| Visual reference | Static PNG topology (repo `assets/`) |
| Product architecture | Vendor admin / user guide topology |
| Connection lifecycle | Vendor session states + exit codes where applicable |
| uvpn monitoring flow | Adapter CLI path + universal probes + diagnosis |

## Platform index

| Platform | Wiki | Repo guide | Visual |
|----------|------|------------|--------|
| OpenVPN | [OpenVPN](OpenVPN) | [openvpn.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/openvpn-architecture.png) |
| WireGuard | [WireGuard](WireGuard) | [wireguard.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/wireguard-architecture.png) |
| IPsec/IKEv2 | [IPsec IKEv2](IPsec-IKEv2) | [ipsec-ikev2.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/ipsec-architecture.png) |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) | [cisco-anyconnect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/cisco-architecture.png) |
| FortiClient | [Fortinet](Fortinet-FortiClient) | [fortinet-forticlient.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/fortinet-architecture.png) |
| GlobalProtect | [GlobalProtect](Palo-Alto-GlobalProtect) | [palo-alto-globalprotect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/globalprotect-architecture.png) |
| Pulse/Ivanti | [Pulse Ivanti](Pulse-Ivanti) | [pulse-ivanti.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md) | [PNG](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/pulse-architecture.png) |

## Enterprise comparison

```mermaid
flowchart TB
    subgraph uvpn [uvpn MonitorEngine]
        E[Engine]
        P[Universal ICMP + DDNS probes]
    end
    subgraph adapters [Vendor CLI adapters v1.0]
        F[fortinet dual CLI Linux Windows]
        G[globalprotect gpctl or globalprotect]
        PU[pulse pulselauncher status]
        C[cisco_anyconnect vpn state]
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
    D --> TD[TUNNEL_DOWN when CLI up + LAN fail]
```

## Pulse — monitoring flow (example)

```mermaid
flowchart TB
    E[MonitorEngine] --> A[pulse adapter]
    A -->|pulselauncher status| CLI[Parse stdout fields]
    CLI -->|empty| EC[Supplement exit code]
    E --> P[ICMP + DDNS probes]
    CLI --> D[Diagnosis]
    EC --> D
    P --> D
    D -->|Connected + LAN fail| TD[TUNNEL_DOWN split tunnel]
    D --> ST[state.json]
```

## GlobalProtect — dual CLI path

```mermaid
flowchart LR
    E[MonitorEngine] --> A[globalprotect adapter]
    A -->|default macOS| GPCTL[gpctl show status]
    A -->|Linux 6.x override| GPCMD[globalprotect show --status]
    GPCTL --> PARSER[Fixture parser]
    GPCMD --> PARSER
    E --> PR[ICMP probes]
    PARSER --> D[Diagnosis]
    PR --> D
```

## FortiClient — platform CLI selection

```mermaid
flowchart LR
    E[MonitorEngine] --> A[fortinet adapter]
    A -->|pick binary| L[Linux forticlient vpn status]
    A -->|pick binary| W[Windows FortiVPN --cli --status]
    L --> PARSE[Fixture parser 7.x]
    W --> PARSE
    E --> P[ICMP probes]
    PARSE --> D[Diagnosis]
    P --> D
```
