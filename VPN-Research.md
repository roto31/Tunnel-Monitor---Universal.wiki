# VPN platform research

Authoritative sources for adapter design and capability claims.

**Full document:** [docs/research/vpn-platforms.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/research/vpn-platforms.md)

## Standards

| Protocol | Reference |
|----------|-----------|
| IPsec / IKEv2 | [RFC 7296 IKEv2](https://www.rfc-editor.org/rfc/rfc7296), [RFC 4301 IPsec](https://www.rfc-editor.org/rfc/rfc4301) |
| WireGuard | [WireGuard protocol](https://www.wireguard.com/protocol/) |
| OpenVPN | [OpenVPN protocol overview](https://openvpn.net/community-docs/openvpn-protocol--overview.html) |

## Enterprise clients (v0.1 implemented)

| Product | Monitoring surface | Source |
|---------|-------------------|--------|
| Cisco Secure Client | `vpn state` CLI | [Admin guide](https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/admin/guide/b-cisco-secure-client-admin-guide-5-0/customize-localize-anyconnect.html) |
| strongSwan IPsec | `swanctl --list-sas` | [swanctl docs](https://docs.strongswan.org/docs/latest/swanctl/swanctl.html) |

## Open source (v0.1 implemented)

| Product | Monitoring surface | Source |
|---------|-------------------|--------|
| OpenVPN | Management interface | [Management interface](https://openvpn.net/community-docs/management-interface.html) |
| WireGuard | `wg show` | [wg(8)](https://manpages.debian.org/bookworm/wireguard-tools/wg.8.en.html) |

## Roadmap (not yet implemented)

| Product | Planned surface | Source |
|---------|----------------|--------|
| Fortinet FortiClient | `forticlient` CLI where documented | [FortiClient docs](https://docs.fortinet.com/product/forticlient) |
| Palo Alto GlobalProtect | `gpctl` / portal API | [GlobalProtect admin](https://docs.paloaltonetworks.com/globalprotect) |
| Pulse Secure / Ivanti | CLI per vendor release | Vendor admin guides |

Use `vpn_type: generic` until a dedicated adapter ships.
