# OpenVPN

[docs/vpn-solutions/openvpn.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md)

## Config

```json
{
  "vpn_type": "openvpn",
  "openvpn_management_host": "127.0.0.1",
  "openvpn_management_port": 7505,
  "remote_lan_ip": "10.8.0.1",
  "remote_wan_ip": "203.0.113.1"
}
```

## Requirement

Enable management interface per [OpenVPN management interface](https://openvpn.net/community-docs/management-interface.html):

```
management localhost 7505
```

## Verify

```bash
uvpn preflight
uvpn check
uvpn explain
```
