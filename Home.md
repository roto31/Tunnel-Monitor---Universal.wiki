> **Canonical source:** [docs/wiki/Home.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/wiki/Home.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# Universal VPN Monitor Wiki

**Connected on screen is not the same as reachable for work.**

---

<!-- story -->
## The afternoon everyone remembers

*A story about consenting adults and very real kinds of trouble. Fiction.*

**Maya** missed her demo to a green icon that said Connected, and by midnight she was still wound tight. **Alex** knew that exact green, took it slowly and showed her what's under the covers. **Jordan** had a Pulse problem and, after some prompting, shared all of it. **Sam** only meant to watch.

<img src="images/story/forum-right-button.svg" width="360" alt="Alex tells Maya the right button is Run check">

uvpn told Maya *where* it hurt: `VPN_NEGOTIATION_FAILED`. IT fixed the route in the morning, and coffee was at 9.

**[Read the whole thing on the main page](https://github.com/roto31/Tunnel-Monitor---Universal#the-afternoon-everyone-remembers)**. Down here the documentation is all business. The people in the margins are not.

**uvpn** runs on **Linux and macOS**, compares VPN client state to probes you care about, and names the mismatch (`VPN_NEGOTIATION_FAILED`, `DDNS_DRIFT`, …) before you fix the wrong layer. It is **not** a VPN client.

> ☕ **Chapter 1 of 18: Coffee at 9**
>
> *Maya said nine. She was there at 8:30, with the good table, her MacBook open and the thread already up.*
>
> <img src="images/story/chapter01-1.svg" width="360" alt="maya_ships_it: I&#x27;m here. Corner table. I saved three chairs. Don&#x27;t make me wait. sam_is_the_noc: I&#x27;m not coming. I&#x27;ll just follow along. maya_ships_it: Three chairs, Sam. sam_is_the_noc: I can count.">
>
> **[Next chapter →](Getting-Started)**
<!-- /story -->

| Situation | Fact |
|-----------|------|
| Split tunnel + green UI | Common; uvpn can flag negotiation/routing |
| Pulse Linux policy gaps | Documented in [Pulse / Ivanti](Pulse-Ivanti) |
| DDNS drift | Checked by uvpn |
| uvpn on iOS | Not shipped |
| Replaces IT / vendor support | No — narrows diagnosis only |

**Writers:** [Brand and voice](Brand-and-Voice) · **Repo landing:** [README](https://github.com/roto31/Tunnel-Monitor---Universal#the-afternoon-everyone-remembers)

**Current release:** **1.1.0** — optional NIST-aligned **status portal** (`uvpn-statusd`). **1.0.0** was first production gate. Adapters: **OpenVPN**, **WireGuard**, **IPsec/IKEv2**, **Cisco AnyConnect**, **Fortinet**, **GlobalProtect**, **Pulse/Ivanti**, **generic**.

One Python engine — **CLI**, **TUI**, **Linux GTK GUI**, **macOS Swift GUI**, optional **HTTPS status portal** (private overlay).

---

## Start here

1. [Getting Started](Getting-Started)
2. [Brand and voice](Brand-and-Voice)
3. [Architecture](Architecture)
4. [VPN platform research (cited)](VPN-Research)
5. [VPN platform diagrams](VPN-Platform-Diagrams)
6. [Troubleshooting](Troubleshooting)
7. [Security](Security) · [Status portal](Status-Portal)

## Interfaces

| Interface | Wiki page |
|-----------|-----------|
| CLI | [CLI](CLI) |
| Universal terminal | [Universal Terminal TUI](Universal-Terminal-TUI) |
| Linux GUI | [Linux GUI](Linux-GUI) |
| macOS GUI | [macOS GUI](macOS-GUI) |
| Operator UX | [GUI Operator Features](GUI-Operator-Features) |
| Status portal (optional) | [Status Portal](Status-Portal) — `uvpn-statusd`, NIST hardening |

## VPN setup guides

- [OpenVPN](OpenVPN)
- [WireGuard](WireGuard)
- [IPsec IKEv2](IPsec-IKEv2)
- [Cisco AnyConnect](Cisco-AnyConnect)
- [Fortinet FortiClient](Fortinet-FortiClient)
- [Palo Alto GlobalProtect](Palo-Alto-GlobalProtect)
- [Pulse / Ivanti](Pulse-Ivanti)

## Platform install

- [Linux install](Linux-Install)
- [macOS install](macOS-Install)
- [Scheduling (systemd / LaunchAgent)](Scheduling)
- [Status portal](Status-Portal) — LAN/Tailscale read-only API
- [Security (NIST)](Security) — architecture, threat model, verification

## Releases

- [Releases](Releases)

---

## Legacy bash monitor

The archived UniFi/site-specific stack lives under [Legacy Overview](Legacy-Overview). **Do not use for new Universal deployments.**
