# WireGuard

[docs/vpn-solutions/wireguard.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/wireguard.md)

## Config

```json
{
  "vpn_type": "wireguard",
  "wireguard_interface": "wg0",
  "remote_lan_ip": "192.168.10.1",
  "remote_wan_ip": "203.0.113.10"
}
```

## Requirement

`wireguard-tools` providing `wg` — see [wg(8)](https://manpages.debian.org/bookworm/wireguard-tools/wg.8.en.html).

## Verify

```bash
wg show wg0
uvpn check
```
