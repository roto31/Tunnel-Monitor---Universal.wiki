# FAQ

## What is "Universal"?

Platform-agnostic P2P VPN monitoring — not the legacy bash UniFi monitor under `legacy/`.

## Which VPNs are fully supported?

OpenVPN, WireGuard, IPsec/IKEv2, Cisco AnyConnect (cited vendor CLIs). Fortinet, GlobalProtect, Pulse use **heuristic** adapters — validate on your host.

## Do all interfaces have the same features?

Yes: status, statistics, logs, diagnostics via **MonitorAPI**.

## WireGuard RFC?

WireGuard protocol: https://www.wireguard.com/protocol/ (not RFC 7539).

## No GUI on Linux server?

Use `bash scripts/uvpn-tui` or CLI.

## macOS menu bar empty?

Run `uvpn check` first to create `~/.config/uvpn/state.json`.
