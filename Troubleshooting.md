# Troubleshooting

[docs/troubleshooting.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/troubleshooting.md)

## First steps

```bash
uvpn preflight
uvpn check
uvpn explain
cat ~/.config/uvpn/state.json
```

## Common diagnoses

| Diagnosis | Action |
|-----------|--------|
| `TUNNEL_DOWN` | Check VPN daemon, routes, firewall |
| `REMOTE_INTERNET_DOWN` | Remote site ISP/gateway |
| `OUR_INTERNET_DOWN` | Local internet / default route |
| `DDNS_DRIFT` | Fix DDNS or update `remote_wan_ip` |
| `VPN_DAEMON_DOWN` | Restart VPN service |
| `UNSUPPORTED_VPN_TYPE` | Use `generic` or pick supported adapter |

## No GTK on Linux

Use [Universal Terminal TUI](Universal-Terminal-TUI).

## Stale macOS menu bar

Run `uvpn check` or add launchd timer — see [macOS Install](macOS-Install).
