# Fortinet FortiClient

**Full guide:** [docs/vpn-solutions/fortinet-forticlient.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md)

**vpn_type:** `fortinet` | **Status:** Production (fixtures)

## Vendor documentation index

| Section | URL |
|---------|-----|
| Product library | https://docs.fortinet.com/product/forticlient |
| Linux CLI 7.4.7 | https://docs.fortinet.com/document/forticlient/7.4.7/administration-guide/41299/forticlient-linux-cli-commands |
| Windows CLI 7.4.7 | https://docs.fortinet.com/document/forticlient/7.4.7/administration-guide/95591/forticlient-windows-cli-commands |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart TD
    forticlient vpn --> status
    status --> uvpn[uvpn parser]
    uvpn --> Probes[Universal probes]
```

---

## 1–9 Vendor sections

See repo guide: `forticlient vpn status`, `FortiVPN.exe --cli --status`, connect/disconnect lifecycle.

## uvpn configuration

```json
{
  "vpn_type": "fortinet",
  "fortinet_binary": "/opt/forticlient/fortivpn",
  "remote_lan_ip": "10.10.0.1",
  "remote_wan_ip": "203.0.113.5"
}
```

## Related

- [Adapter Version Matrix](Adapter-Version-Matrix)
