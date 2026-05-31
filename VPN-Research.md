# VPN platform research

Authoritative sources for adapter design and capability claims.

**Full document:** [docs/architecture/research-vpn-platforms.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/research-vpn-platforms.md)

## Standards

| Protocol | Reference |
|----------|-----------|
| IPsec / IKEv2 | [RFC 7296 IKEv2](https://www.rfc-editor.org/rfc/rfc7296), [RFC 4301 IPsec](https://www.rfc-editor.org/rfc/rfc4301) |
| WireGuard | [WireGuard protocol](https://www.wireguard.com/protocol/) |
| OpenVPN | [OpenVPN protocol overview](https://openvpn.net/community-docs/openvpn-protocol--overview.html) |

## Production adapters (v1.0)

| Product | Monitoring surface | Validation |
|---------|-------------------|------------|
| OpenVPN | Management interface | Vendor docs + tests |
| WireGuard | `wg show dump` | man page + tests |
| strongSwan IPsec | `swanctl --list-sas` | strongSwan docs |
| Cisco Secure Client | `vpn state` CLI | Cisco admin guide |
| Fortinet FortiClient | `fortivpn vpn status` | [Version matrix](Adapter-Version-Matrix) + fixtures |
| Palo Alto GlobalProtect | `gpctl show status` | Fixtures (documented-at) |
| Pulse / Ivanti | `pulselauncher status` | [Pulse CLI contract](Pulse-CLI-Contract) + fixtures |

Fixture provenance: vendor documentation excerpts only (no lab in v1.0 scope).

## Generic fallback

`vpn_type: generic` — reachability probes only. Use when no vendor client CLI is installed.
