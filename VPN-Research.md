# VPN platform research

**Full document:** [docs/architecture/research-vpn-platforms.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/research-vpn-platforms.md)

**Per-platform vendor guides (uniform layout):** [docs/vpn-solutions/](https://github.com/roto31/Tunnel-Monitor---Universal/tree/main/docs/vpn-solutions)

## Standards

| Protocol | Reference |
|----------|-----------|
| IKEv2 | [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) |
| IPsec | [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301) |
| WireGuard | [wireguard.com/protocol](https://www.wireguard.com/protocol/) |
| OpenVPN | [OpenVPN protocol overview](https://openvpn.net/community-docs/openvpn-protocol--overview.html) |

## Production adapters (v1.0)

| Product | Wiki | Vendor portal |
|---------|------|---------------|
| OpenVPN | [OpenVPN](OpenVPN) | openvpn.net |
| WireGuard | [WireGuard](WireGuard) | wireguard.com |
| IPsec/IKEv2 | [IPsec IKEv2](IPsec-IKEv2) | strongswan.org |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) | cisco.com |
| FortiClient | [Fortinet](Fortinet-FortiClient) | docs.fortinet.com |
| GlobalProtect | [GlobalProtect](Palo-Alto-GlobalProtect) | docs.paloaltonetworks.com |
| Pulse/Ivanti | [Pulse Ivanti](Pulse-Ivanti) | **help.ivanti.com/ps** (not pulsesecure.net) |

Fixture provenance: vendor documentation excerpts only.

See [VPN Platform Diagrams](VPN-Platform-Diagrams) for Mermaid architecture and monitoring flows.
