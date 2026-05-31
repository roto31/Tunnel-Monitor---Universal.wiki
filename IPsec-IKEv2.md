# IPsec IKEv2

[docs/vpn-solutions/ipsec-ikev2.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md)

## Config

```json
{
  "vpn_type": "ikev2",
  "ipsec_backend": "swanctl",
  "remote_lan_ip": "192.168.1.1",
  "remote_wan_ip": "198.51.100.1"
}
```

Use `vpn_type` `ipsec` or `ikev2`.

## Requirement

strongSwan with `swanctl` — [swanctl documentation](https://docs.strongswan.org/docs/latest/swanctl/swanctl.html).

Standards: [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301).

## Verify

```bash
swanctl --list-sas
uvpn check
```
