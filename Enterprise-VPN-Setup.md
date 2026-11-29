# Enterprise VPN setup (uvpn)

<!-- quip -->
> 💬 **maya_ships_it:** Corporate. Buttoned up. We'll see.
<!-- /quip -->

Full incorporated guides (sections 1–9, diagrams, visuals, uvpn config) live on each platform wiki page—not summaries.

| Product | Wiki guide |
|---------|------------|
| FortiClient | [Fortinet FortiClient](Fortinet-FortiClient) |
| GlobalProtect | [Palo Alto GlobalProtect](Palo-Alto-GlobalProtect) |
| Pulse / Ivanti | [Pulse Ivanti](Pulse-Ivanti) |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) |

Open-source adapters: [OpenVPN](OpenVPN), [WireGuard](WireGuard), [IPsec IKEv2](IPsec-IKEv2).

Repo tree: [docs/vpn-solutions/](https://github.com/roto31/Tunnel-Monitor---Universal/tree/main/docs/vpn-solutions) · [VPN Platform Diagrams](VPN-Platform-Diagrams)

## Deployment

1. [Getting Started](Getting-Started)
2. Set matching `vpn_type` (not `generic` when vendor CLI exists)
3. [Scheduling](Scheduling) for periodic `uvpn check`

```bash
uvpn preflight && uvpn check && uvpn explain
```

Legacy bash enterprise patterns: [Legacy Overview](Legacy-Overview).
