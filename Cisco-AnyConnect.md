# Cisco AnyConnect

**Full guide:** [docs/vpn-solutions/cisco-anyconnect.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md)

**vpn_type:** `cisco_anyconnect`

## Vendor documentation index

| Section | URL |
|---------|-----|
| Secure Client 5 admin guide | https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/admin/guide/b-cisco-secure-client-admin-guide-5-0/customize-localize-anyconnect.html |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart LR
    SecureClient -->|SSL VPN| Headend
    uvpn -->|vpn state| SecureClient
    uvpn --> Probes[LAN/WAN probes]
```

---

## 1–9 Vendor sections

See repo guide: `vpn state`, `vpn stats`, client-only scope (not ASA site-to-site).

## uvpn configuration

```json
{
  "vpn_type": "cisco_anyconnect",
  "cisco_vpn_binary": "/opt/cisco/secureclient/bin/vpn",
  "remote_lan_ip": "10.1.0.1",
  "remote_wan_ip": "203.0.113.1"
}
```

## uvpn verify

```bash
vpn state && uvpn check
```
