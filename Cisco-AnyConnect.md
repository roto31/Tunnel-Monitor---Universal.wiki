# Cisco AnyConnect

[docs/vpn-solutions/cisco-anyconnect.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/cisco-anyconnect.md)

## Config

```json
{
  "vpn_type": "cisco_anyconnect",
  "cisco_vpn_binary": "/opt/cisco/secureclient/bin/vpn",
  "remote_lan_ip": "10.0.0.1",
  "remote_wan_ip": "198.51.100.1"
}
```

## Requirement

Cisco Secure Client with `vpn` CLI — [admin guide](https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/admin/guide/b-cisco-secure-client-admin-guide-5-0/customize-localize-anyconnect.html).

## Verify

```bash
vpn state
uvpn check
```
