# IPsec IKEv2

**Full guide:** [docs/vpn-solutions/ipsec-ikev2.md](https://github.com/roto1231/XCode Projects/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md)

**vpn_type:** `ipsec` or `ikev2`

## Vendor documentation index

| Section | URL |
|---------|-----|
| swanctl | https://docs.strongswan.org/docs/latest/swanctl/swanctl.html |
| RFC 7296 (IKEv2) | https://www.rfc-editor.org/rfc/rfc7296 |

---

## Diagrams (vendor + uvpn)

```mermaid
flowchart LR
    swanctl --> charon
    charon <-->|IKE_SA / CHILD_SA| Peer
    uvpn -->|list-sas| swanctl
```

---

## 1–9 Vendor sections

See repo guide: strongSwan `swanctl --list-sas`, legacy `ipsec statusall`, IKE vs CHILD SA.

## uvpn configuration

```json
{
  "vpn_type": "ikev2",
  "ipsec_tool": "swanctl",
  "remote_lan_ip": "192.168.1.1",
  "remote_wan_ip": "198.51.100.1"
}
```

## uvpn verify

```bash
swanctl --list-sas && uvpn check
```
