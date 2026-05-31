# Pulse / Ivanti Secure Access Client

**Full guide:** [docs/vpn-solutions/pulse-ivanti.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/pulse-ivanti.md)

**vpn_type:** `pulse` | **Status:** Production (CLI + fixtures)

> **Do not use** `https://docs.pulsesecure.net/` — retired (404 / “Not a file”). Use **Ivanti Product Help:** https://help.ivanti.com/ps/

---

## Vendor documentation index

| Section | URL |
|---------|-----|
| Product help home | https://help.ivanti.com/ps/ |
| ISAC 22.x admin guide | https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/ |
| Installation | https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/installation_overview.htm |
| CLI launcher | https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/cli_launcher.htm |
| Linux CLI | https://help.ivanti.com/ps/help/en_US/ISAC/vNow/linux-qsg/using-linux-client-command-line.htm |

---

## Diagrams (vendor + uvpn)

### Product architecture

```mermaid
flowchart LR
    ISAC[Ivanti Secure Access Client] --> GW[Ivanti Connect Secure / Policy Secure]
    GW --> LAN[Corporate LAN]
```

### Connection lifecycle

```mermaid
stateDiagram-v2
    [*] --> Connecting
    Connecting --> Connected: exit 0
    Connecting --> Failed: exit 2
    Connected --> Disconnected: signout
    Disconnected --> [*]
```

### uvpn monitoring

```mermaid
flowchart LR
    uvpn -->|pulselauncher status| CLI
    uvpn -->|ping| Probes
    CLI --> Diagnosis
    Probes --> Diagnosis
```

---

## 1. Product overview

Ivanti Secure Access Client (formerly Pulse Secure) — desktop VPN to Connect Secure / Policy Secure gateways.

## 2. Installation and deployment

Default vs preconfigured (`.pulsepreconfig`) installers. Linux binary: `/opt/pulsesecure/bin/pulselauncher`.

## 3. CLI and management interface

**Connect (vendor):** `pulselauncher -url … -u … -p … -r …`  
**Monitor (uvpn):** `pulselauncher status` → `Connection Status: Connected`

## 4. Connection lifecycle

Connect → connected → suspend/resume/signout/stop per launcher args.

## 5. Status and monitoring

Adapter CLI + universal ICMP probes. Use `vpn_type: pulse`, not `generic`, when client installed.

## 6. Authentication and certificates

Password (`-u/-p/-r`) or cert (`-cert`) per [CLI launcher doc](https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/cli_launcher.htm).

## 7. Logging and diagnostics

Linux: `-L loglevel`. uvpn stores CLI snippet in `state.json`.

## 8. Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| -1 | Client not running |
| 2 | Connection failed |
| 7 | Timeout |

Full table in repo guide.

## 9. Vendor troubleshooting

Trusted Server required on Linux CLI. Role-mapping UI conflicts → exit 2.

---

## uvpn configuration

```json
{
  "vpn_type": "pulse",
  "pulse_binary": "pulselauncher",
  "remote_lan_ip": "10.0.0.1",
  "remote_wan_ip": "203.0.113.1"
}
```

## uvpn verify

```bash
uvpn preflight && uvpn check && uvpn explain
```

## Related

- [Pulse CLI Contract](Pulse-CLI-Contract)
- [Adapter Version Matrix](Adapter-Version-Matrix)
