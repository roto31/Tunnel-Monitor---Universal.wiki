# Palo Alto GlobalProtect

**Full guide:** [docs/vpn-solutions/palo-alto-globalprotect.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md)

**vpn_type:** `globalprotect` | **Status:** Production (fixtures)

## Vendor documentation index

| Section | URL |
|---------|-----|
| GlobalProtect docs | https://docs.paloaltonetworks.com/globalprotect |
| Linux CLI | https://docs.paloaltonetworks.com/globalprotect/user-guide/6-3/globalprotect-app-for-linux/use-the-globalprotect-app-for-linux |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart LR
    GPApp[GlobalProtect app] --> Portal
    Portal --> Gateway
    uvpn -->|gpctl show status| GPApp
    uvpn --> Probes[LAN probes]
```

---

## 1–9 Vendor sections

See repo guide: `gpctl show status` (uvpn default), `globalprotect show --status` (Linux 6.x alternative).

## uvpn configuration

```json
{
  "vpn_type": "globalprotect",
  "globalprotect_binary": "/Applications/GlobalProtect.app/Contents/Resources/gpctl",
  "remote_lan_ip": "172.16.0.1",
  "remote_wan_ip": "198.51.100.20"
}
```

## Related

- [Adapter Version Matrix](Adapter-Version-Matrix)
