# FAQ

<!-- quip -->
> 💬 **maya_ships_it:** I have questions.
>
> 💬 **alex.freelance:** I like being asked back.
<!-- /quip -->

## What is "Universal"?

Platform-agnostic P2P VPN monitoring — not the legacy bash UniFi monitor under `legacy/`.

## Which VPNs are fully supported?

**Production (v1.0):** OpenVPN, WireGuard, IPsec/IKEv2, Cisco AnyConnect, Fortinet FortiClient, GlobalProtect, Pulse/Ivanti (fixture-validated against vendor docs).

Use `generic` for reachability-only when no vendor CLI is present.

## Is 0.2.0 a production release?

No. **0.2.0** was a development pre-release. **1.0.0** is the first production gate.

## Do all interfaces have the same features?

Yes: status, statistics, logs, diagnostics, explain, preflight, adapters via **MonitorAPI** (CLI, TUI, Linux GTK, macOS menu bar).

## WireGuard RFC?

WireGuard protocol specification (not RFC 7539, which defines ChaCha20-Poly1305).

## No GUI on Linux server?

Use `bash scripts/uvpn-tui` or CLI.

<!-- quip -->
> 💬 **maya_ships_it:** Nothing's lighting up. 🫠
>
> 💬 **alex.freelance:** Read on. It happens.
<!-- /quip -->

## macOS menu bar empty?

Run `uvpn check` first to create `~/.config/uvpn/state.json`.

## Stale state banner?

macOS GUI shows orange warning when `state.json` timestamp is older than 12 minutes. Run `uvpn check` or install [Scheduling](Scheduling).
