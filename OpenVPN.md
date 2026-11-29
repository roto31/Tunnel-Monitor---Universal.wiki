> **Canonical source (edit in repo):** [openvpn.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/openvpn.md) — regenerate this wiki page with `python3 scripts/sync-wiki-vpn-guides.py`.

---

# OpenVPN

<!-- quip -->
> ☕ **Chapter 15 of 18: Open Sundays**
>
> **Alex:** Sam, you should add Sundays too.
>
> 📱 *Sam, by text:* I do not need to add anything. My Sundays are open.
>
> **Maya:** All of them?
>
> 📱 *Sam, by text:* Every one since the paperwork cleared.
>
> *Nobody at the table made a joke. Maya read it twice.*
>
> **Maya:** That is a lot of open, Sam.
>
> 📱 *Sam, by text:* Do not be nice to me. I will not know where to look.
>
> *She had begun to suspect he knew exactly where to look.*
>
> [← Previous](Scheduling) · *The scene continues down this page.*
<!-- /quip -->

**vpn_type:** `openvpn`  
**Reference:** OpenVPN 2.x community management interface and protocol overview

## uvpn at a glance

Queries the OpenVPN **management TCP socket** for `state` and optional `status`. Without management enabled, only weak process detection remains—configure `openvpn_management` for production monitoring.

---

## Incorporated reference map

| Topic | Source material (maintainer record) | Sections |
|-------|--------------------------------------|----------|
| Management interface | OpenVPN community — management interface spec | §3, §4, §8 |
| Protocol / data channel | OpenVPN protocol overview | §1 |
| Reference manual | OpenVPN 2.6 option reference | §2 |

---

## Visual reference

![OpenVPN management socket and data channel](images/openvpn-architecture.png)

## Diagrams

```mermaid
flowchart LR
    OC[openvpn process] <-->|TLS data channel UDP/TCP| OS[remote server]
    MGMT[management TCP localhost] --- OC
    uvpn -->|state status commands| MGMT
    uvpn --> P[ICMP probes separate path]
```

```mermaid
stateDiagram-v2
    [*] --> CONNECTING
    CONNECTING --> CONNECTED: management state CONNECTED
    CONNECTING --> RECONNECTING: link flap
    RECONNECTING --> CONNECTED
    CONNECTING --> EXITING: fatal error
    CONNECTED --> EXITING: quit or stop
    CONNECTING --> SECONDARY: multi-process mode
    EXITING --> [*]
```

```mermaid
sequenceDiagram
    participant U as uvpn adapter
    participant M as management socket
    participant O as openvpn
    U->>M: connect TCP
    M-->>U: greeting line
    U->>M: state
    O-->>M: CONNECTED timestamp
    M-->>U: state line
    U->>M: status optional
    M-->>U: routing byte counters
```

```mermaid
flowchart LR
    E[MonitorEngine] --> A[openvpn adapter]
    A -->|requires openvpn_management| MGMT[management socket]
    A -->|fallback weak| PROC[process grep only]
    E --> P[ICMP probes]
    MGMT --> D[Diagnosis]
    PROC --> D
    P --> D
    D --> ST[state.json]
    ST --> RED[PublicStatusDTO DLP]
    RED --> SD[statusd optional HTTPS]
```

---

## 1. Product overview

OpenVPN builds encrypted tunnels over UDP or TCP using OpenSSL/TLS for control channel setup. The **management interface** is a text protocol on a local TCP port allowing privileged clients to query live state without parsing log files.

uvpn treats `CONNECTED` in management state output as control-plane up.

---

## 2. Installation and deployment

Install OpenVPN from distribution packages or vendor bundles. Enable management in client or server config:

```text
management 127.0.0.1 7505
management-query-passwords
```

Bind address and port must match `openvpn_management` in uvpn config. Restrict management to localhost on shared hosts.

---

## 3. CLI and management interface

Connect with netcat or uvpn’s adapter to the management port. Line-oriented commands include:

| Command | Response content |
|---------|------------------|
| `state` | Current state machine position and description |
| `status` | Routing table version, virtual addresses, byte counters |
| `log` | Recent log events |
| `help` | Available commands |
| `quit` | Close management session |

After connect, read the greeting line before issuing commands. Some builds require `hold release` when `--management-hold` is configured.

### 3.1 Example management session

```text
>INFO:OpenVPN Management Interface Version 5 -- type 'help' for more info
state
>STATE:1690000000,CONNECTED,SUCCESS,10.8.0.6,203.0.113.20,1194,,
status
>ROUTING_TABLE
VPNROUTE,10.8.0.0/24,10.8.0.1,,
>GLOBAL_STATS
END
quit
>BYE
```

uvpn issues `state` (and optionally `status`) over TCP; it does not drive `username` / password prompts on the management channel.

### 3.2 State lines (monitoring-relevant)

Management `state` replies use comma-separated records. The second field is the high-level state name uvpn maps:

| State token | uvpn interpretation |
|-------------|---------------------|
| `CONNECTED` | Control plane up |
| `CONNECTING` | Negotiation in progress |
| `RECONNECTING` | Session rebuilding |
| `EXITING` | Shutting down |

Bind management to loopback (`127.0.0.1`) or a Unix socket; the protocol is cleartext.

### 3.3 Server vs client deployments

| Role | Typical uvpn host | Notes |
|------|-------------------|--------|
| Road-warrior client | Laptop / workstation running OpenVPN | Enable `management` in client `.conf` |
| Site-to-site endpoint | Router or gateway with local management port | Probe from the host that runs `openvpn` |
| Remote server only | Not on the OpenVPN process host | Use `generic` ICMP from a routed LAN client |

---

<!-- quip -->
> ☕ 📱 *Sam, by text:* I remember how it goes. Great first connection. Then maintenance.
>
> **Maya:** Some of us enjoy maintenance.
<!-- /quip -->

## 4. Connection lifecycle

Documented client states include **CONNECTING**, **CONNECTED**, **RECONNECTING**, **EXITING**, and **SECONDARY** (secondary process). uvpn maps CONNECTED to tunnel-up; RECONNECTING may appear as degraded depending on probe results.

---

## 5. Status and monitoring

| Layer | Method |
|-------|--------|
| Control plane | Management `state` |
| Throughput / routes | Management `status` (statistics collection) |
| Data plane | ICMP probes |

---

## 6. Authentication and certificates

Authentication stacks (certificates, username/password, MFA plugins) are configured in profile files—not via management queries. uvpn does not handle credentials.

---

<!-- quip -->
> ☕ 📱 *Sam, by text:* The log is where you find out when it stopped.
>
> **Maya:** Or that it only paused.
<!-- /quip -->

## 7. Logging and diagnostics

Management `log` returns recent events; file-based logs remain the source for deep troubleshooting. Increase `verb` in profile for detail.

---

## 8. Exit codes and return values

Process exit codes reflect daemon shutdown or fatal errors—not minute-to-minute tunnel health. uvpn prefers management state over PID checks.

---

<!-- quip -->
> ☕ 📱 *Sam, by text:* When it drops, you talk about it or you do not.
>
> **Maya:** We talk. Preferably close up.
>
> 📱 *Sam, by text:* Noted. From a safe distance.
>
> [← Previous](Scheduling) · **[Next chapter →](UniFi-Gateway)**
<!-- /quip -->

## 9. Product troubleshooting

| Observation | Action |
|-------------|--------|
| Connection refused on management port | Verify directive and that daemon is running |
| Stuck CONNECTING | Inspect cert/auth in OpenVPN log |
| CONNECTED but LAN down | Routing or `--redirect-gateway` scope |

---

## uvpn configuration

```json
{
  "vpn_type": "openvpn",
  "openvpn_management": "127.0.0.1:7505",
  "remote_lan_ip": "192.168.50.1",
  "remote_wan_ip": "203.0.113.20",
  "remote_ddns": "site.example.com"
}
```

---

## uvpn monitoring

```bash
uvpn preflight && uvpn check && uvpn statistics
```

Without management: use `"vpn_type": "generic"` if only ICMP matters.

---

## Supported versions

OpenVPN 2.4+ with management enabled.

---

## uvpn troubleshooting

- Management disabled → enable or switch adapter.
- State CONNECTED + probe fail → `TUNNEL_DOWN`.

---

## Citations

| Topic | Authoritative source |
|-------|---------------------|
| Management interface overview | [OpenVPN Management Interface](https://openvpn.net/community-docs/management-interface.html) |
| Management protocol detail | [management-notes.txt (OpenVPN source)](https://github.com/OpenVPN/openvpn/blob/master/doc/management-notes.txt) |
| `--management` directive | [management-options.rst](https://github.com/OpenVPN/openvpn/blob/master/doc/man-sections/management-options.rst) |

Manifest: [`openvpn.yaml`](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/manifests/openvpn.yaml)

---

## Full troubleshooting runbook

[troubleshooting/openvpn.md](../troubleshooting/openvpn.md) · [universal.md](../troubleshooting/universal.md)

---

## Related

- [plugin-adapters.md](Plugin-Development-Guide)
