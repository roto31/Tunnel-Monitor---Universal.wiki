# Enterprise VPN setup (uvpn)

Enterprise SSL VPN clients are **first-class uvpn adapters** (v1.0). Each guide mirrors vendor admin-guide sections with working documentation links.

## Guides (uniform layout)

| Product | Wiki | Repo doc |
|---------|------|----------|
| FortiClient | [Fortinet FortiClient](Fortinet-FortiClient) | [fortinet-forticlient.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md) |
| GlobalProtect | [Palo Alto GlobalProtect](Palo-Alto-GlobalProtect) | [palo-alto-globalprotect.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md) |
| Pulse / Ivanti | [Pulse Ivanti](Pulse-Ivanti) | [pulse-ivanti.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md) |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) | [cisco-anyconnect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md) |

**Pulse/Ivanti docs:** use https://help.ivanti.com/ps/ — **not** `docs.pulsesecure.net` (retired).

## Typical deployment

1. Install uvpn: [Getting Started](Getting-Started)
2. Install vendor VPN client on the monitored host
3. Set `vpn_type` to the vendor adapter (not `generic` when CLI is available)
4. Configure probes: `remote_lan_ip`, `remote_wan_ip`, optional `remote_ddns`
5. Enable scheduling: [Scheduling](Scheduling)

```bash
uvpn preflight
uvpn check
uvpn explain
```

## Validation

- Fixture-validated CLI parsers (vendor-doc excerpts)
- [Adapter Version Matrix](Adapter-Version-Matrix)
- [Pulse CLI Contract](Pulse-CLI-Contract)

## Legacy bash enterprise notes

Pre-uvpn enterprise patterns (LAN client + sidecar only): see [Legacy Overview](Legacy-Overview).
