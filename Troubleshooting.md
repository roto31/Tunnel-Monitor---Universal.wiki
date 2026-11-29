> **Canonical source:** [README.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/troubleshooting/README.md) — sync via `python3 scripts/sync-wiki-troubleshooting.py`.

---

# uvpn troubleshooting index

<!-- quip -->
> 💬 **sam_is_the_noc:** Something's down. Everyone act natural.
>
> 💬 **maya_ships_it:** Start at the top. Take your time.
<!-- /quip -->

Most VPN outages are not dramatic—they are **misleading**. The icon is green, the share does not open, and everyone argues about Wi‑Fi. These runbooks separate *what the client says* from *what actually answers*, with flowcharts you can follow at 11 p.m. without a NOC.

Dual-audience format modeled after [legacy/Public/docs/troubleshooting.md](Troubleshooting-Legacy-Public): **quick steps** for operators, **technical depth** for engineers. Tone: [brand/narrative-and-voice.md](Brand-and-Voice).

**External sharing:** Optional [status portal](Status-Portal) returns redacted diagnostics only—see [threat model](Security-Threat-Model).

```mermaid
flowchart LR
    CHECK[uvpn check] --> ST[state.json]
    ST --> RED[PublicStatusDTO]
    RED --> SD[statusd HTTPS]
    SD -.->|read only| CHECK
```

## Universal (all `vpn_type` values)

| Document | Contents |
|----------|----------|
| [universal.md](Troubleshooting-Universal) | Diagnosis codes, alert timing, master decision flow, GUI/CLI tools |

## Per-platform workflows

Each guide includes symptom tables, **Mermaid troubleshooting flowcharts**, adapter CLI checks, log locations, and mapping to uvpn diagnoses.

| Platform | `vpn_type` | Guide |
|----------|------------|--------|
| OpenVPN | `openvpn` | [openvpn.md](Troubleshooting-OpenVPN) |
| WireGuard | `wireguard` | [wireguard.md](Troubleshooting-WireGuard) |
| IPsec / IKEv2 | `ipsec`, `ikev2` | [ipsec-ikev2.md](Troubleshooting-IPsec-IKEv2) |
| Cisco Secure Client | `cisco_anyconnect` | [cisco-anyconnect.md](Troubleshooting-Cisco-AnyConnect) |
| FortiClient | `fortinet`, `forticlient` | [fortinet-forticlient.md](Troubleshooting-Fortinet) |
| GlobalProtect | `globalprotect`, `gp` | [palo-alto-globalprotect.md](Troubleshooting-GlobalProtect) |
| Pulse / Ivanti ISAC | `pulse`, `ivanti` | [pulse-ivanti.md](Troubleshooting-Pulse-Ivanti) |
| Generic reachability | `generic` | [generic.md](Troubleshooting-Generic) |

## Product guides (install + CLI reference)

Platform setup and incorporated vendor material: [../vpn-solutions/README.md](VPN-Research).

## First commands (every install)

```bash
uvpn preflight
uvpn check
uvpn explain
uvpn statistics   # when implemented for your build
```

| Path | Role |
|------|------|
| `~/.config/uvpn/config.json` (Linux) | Monitor configuration |
| `/etc/uvpn/config.json` | systemd deployment |
| `~/.config/uvpn/state.json` | Last snapshot + diagnosis |

Legacy site-specific bash monitor: [Troubleshooting-Legacy-Public](Troubleshooting-Legacy-Public) (UniFi gateway SSH dedup, WAN Guard — **not** part of uvpn core).
