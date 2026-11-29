# UniFi Gateway

<!-- quip -->
> ☕ **Chapter 16 of 18: Two tables over**
>
> *Maya sent a message and watched a man two tables over laugh at his phone.*
>
> **Maya:** Sam.
>
> **Sam:** Coincidence.
>
> **Maya:** He's wearing a UniFi shirt.
>
> **Sam:** ...I was in the area. I like to watch things stay up.
>
> **Maya:** No proposal chosen, you said. Here's one. There's a chair here.
>
> **Sam:** I'm comfortable where I am.
>
> *He did not look comfortable. He looked like a man who had ironed the shirt.*
>
> *Sam crossed one leg, uncrossed it and moved his chair under the table. Then he went for a refill, by the long way. He was gone a while and came back with the cup still empty.*
>
> **Maya:** No coffee?
>
> **Sam:** Forgot what I went for.
>
> <img src="images/story/sam-up.svg" width="360" alt="Sam&#x27;s Tunnel Monitor showing UP and healthy">
>
> [← Previous](OpenVPN) · **[Next chapter →](Troubleshooting-Universal)**
<!-- /quip -->

**Paths:** `adapters/unifi-gateway/` (v2 adapter) or `Public/unifi/` (sanitized bundle)

**Install root:** `/data/tunnel-monitor/` (survives UniFi firmware updates)

## Install

```bash
scp -r adapters/unifi-gateway/ root@GATEWAY_LAN:/root/tunnel-monitor-src
ssh root@GATEWAY_LAN
cd /root/tunnel-monitor-src && bash install.sh
nano /data/tunnel-monitor/config.env
tunnel-check --test-email
systemctl start tunnel-monitor.service
```

Re-run `install.sh` after firmware updates if systemd units were wiped.

## What runs

- `monitor.sh` → thin wrapper → `monitor-engine.sh --role gateway`
- Timer: every 5 minutes
- State file: `/data/tunnel-monitor/state` (`N:UP` / `N:DOWN`)
- Alert email includes **ipsec/strongSwan diagnostics** via adapter hook

## Supported hardware

UDM, UDM-Pro, UDM-SE, UDR, UDR7 — any UniFi gateway with Linux + systemd and `/data/` persistence.

## Optional modules

| Module | Path | Default |
|--------|------|---------|
| WAN Guard | `modules/wan-guard/` | manual install |
| OpenVPN recover | `openvpn-recover.sh` | **off** (`RECOVER_ENABLED=0`) |

## CLI

```bash
tunnel-check                  # show state line
tunnel-check --test-email
systemctl list-timers tunnel-monitor.timer
journalctl -u tunnel-monitor.service -n 50
```

See [WAN Guard](WAN-Guard) for dual-WAN DDNS protection.
