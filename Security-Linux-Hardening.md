> **Canonical source:** [docs/security/host-hardening-linux.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/security/host-hardening-linux.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# Linux host hardening — uvpn-statusd

<!-- quip -->
> 🔒 **Under the covers: Jordan**
>
> *Excusing himself, chapter 12*
>
> 💭 *If I stand up now, carry the laptop. A laptop is a perfectly normal thing to take to a restroom.*
>
> 💭 *She said all the layers. She was looking at me on "all." Or at the napkins.*
>
> 💭 *I do get hints. I get them nine minutes late. Nine minutes ago her sleeve brushed my arm. Oh no. It is now.*
>
> 💭 *Least privilege. Ask only for what you need. I would not know where to stop.*
>
> 💭 *Water. Collar. Think about certificate expiry. Certificates are very calming. Mostly.*
>
> [← Previous](Security-macOS-Hardening) · **[Next →](Security-NIST-Architecture)**
<!-- /quip -->

## Users and permissions

```bash
sudo useradd -r -s /usr/sbin/nologin uvpn-status 2>/dev/null || true
sudo usermod -aG uvpn uvpn-status   # read state.json group
sudo chmod 0640 /etc/uvpn/state.json
sudo chgrp uvpn-status /etc/uvpn/state.json
sudo chmod 0600 /etc/uvpn/status-token
sudo chown root:uvpn-status /etc/uvpn/status-token
```

Monitor checks run as root or `uvpn` via timer; portal runs as **`uvpn-status`** (read-only).

## Install

```bash
sudo bash src/deploy/linux/install-statusd.sh
```

## Firewall (SC-7)

Example: [nftables-uvpn-statusd.nft.example](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/src/deploy/statusd/nftables-uvpn-statusd.nft.example)

Allow inbound `tcp/8443` only from Tailscale `100.64.0.0/10` or your management CIDR. Default deny on public interface.

## TLS (SC-8)

Use [Caddyfile.example](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/src/deploy/statusd/Caddyfile.example) on the same host; proxy to `127.0.0.1:8080`.

## Time sync (AU-8)

```bash
timedatectl status
# chrony or systemd-timesyncd active
```

## Verify

```bash
systemd-analyze security uvpn-statusd.service
ss -tlnp | grep 8080
curl -sS -H "Authorization: Bearer $(sudo cat /etc/uvpn/status-token)" https://$(tailscale ip -4):8443/api/v1/status
```
