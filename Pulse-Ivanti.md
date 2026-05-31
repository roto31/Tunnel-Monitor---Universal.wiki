# Pulse / Ivanti

**Full incorporated guide (repo):** [pulse-ivanti.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md)

**vpn_type:** `pulse` | **Pinned:** ISAC 22.x

Product material below is reworded from Ivanti administration publications. Authoritative vendor links are in **Citations**.

---

## Visual reference

![Ivanti ISAC topology](https://github.com/roto1231/Tunnel-Monitor---Universal/raw/main/docs/vpn-solutions/assets/pulse-architecture.png)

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
flowchart TB
    E[MonitorEngine] --> A[pulse adapter]
    A -->|pulselauncher status| CLI[Parse stdout fields]
    CLI -->|empty| EC[Supplement exit code]
    E --> P[ICMP + DDNS probes]
    CLI --> D[Diagnosis]
    EC --> D
    P --> D
    D -->|Connected + LAN fail| TD[TUNNEL_DOWN split tunnel]
    D --> ST[state.json]
```

```mermaid
stateDiagram-v2
    [*] --> Stopped: service down exit -1
    Stopped --> Connecting: connect -url -u -p -r
    Connecting --> Connected: tunnel up exit 0
    Connecting --> Failed: gateway auth policy exit 2-8
    Connected --> Suspended: -suspend -url
    Suspended --> Connected: -resume -url
    Connected --> Disconnected: -signout -url
    Connected --> Stopped: -stop all sessions
    Disconnected --> [*]
    Failed --> [*]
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

## Citations

| Topic | Source |
|-------|--------|
| Installation | [Deploying ISAC](https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/installation_overview.htm) |
| CLI launcher | [Command-line Launcher](https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/cli_launcher.htm) |
| Linux CLI | [Linux QSG command line](https://help.ivanti.com/ps/help/en_US/ISAC/vNow/linux-qsg/using-linux-client-command-line.htm) |
| uvpn contract | [Pulse CLI Contract](Pulse-CLI-Contract) |

## Related

- [Pulse CLI Contract](Pulse-CLI-Contract)
- [Adapter Version Matrix](Adapter-Version-Matrix)
- [VPN Platform Diagrams](VPN-Platform-Diagrams)
