# Pulse / Ivanti

**Full incorporated guide (repo):** [pulse-ivanti.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md)

**vpn_type:** `pulse` | **Pinned:** ISAC 22.x

All product material below is reworded from Ivanti administration publications—no external vendor links.

---

## Incorporated reference map

| Topic | Maintainer record |
|-------|-------------------|
| Installation | isac-install |
| CLI launcher | isac-cli-launcher |
| Linux CLI | isac-linux-cli |

---

## Diagrams

```mermaid
flowchart LR
    ISAC --> GW[Ivanti gateway]
    uvpn -->|status| ISAC
    uvpn --> Probes
```

---

## Summary (sections 1–9)

1. **Overview** — ISAC desktop agent for Connect Secure / Policy Secure L3 VPN.
2. **Install** — Default, preconfigured, or non-admin Windows installer patterns.
3. **CLI** — `pulselauncher` connect/disconnect switches; uvpn uses `status` subcommand.
4. **Lifecycle** — Connect, suspend, resume, sign-out, stop.
5. **Monitoring** — CLI session text + ICMP probes.
6. **Auth** — Password, certificate, or cookie-based launcher login (uvpn does not authenticate).
7. **Logging** — Linux `-L` levels; GUI diagnostics elsewhere.
8. **Exit codes** — -1 through 100 documented launcher return set.
9. **Troubleshooting** — Trusted Server on Linux; role-mapping UI conflicts.

## uvpn config

```json
{ "vpn_type": "pulse", "pulse_binary": "pulselauncher", "remote_lan_ip": "10.0.0.1" }
```

## Related

- [Pulse CLI Contract](Pulse-CLI-Contract)
- [Adapter Version Matrix](Adapter-Version-Matrix)
