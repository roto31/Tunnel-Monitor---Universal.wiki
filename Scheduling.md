> **Canonical source:** [docs/wiki/Scheduling.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/wiki/Scheduling.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# Scheduling

<!-- quip -->
> ☕ **Chapter 9 of 12: A standing thing**
>
> **Maya:** How often does it check on you?
>
> **Alex:** By default, every five minutes.
>
> **Maya:** I've never had anyone that consistent.
>
> **Jordan:** You can schedule it. Even I got that one.
>
> **Maya:** Is anyone at this table free every Sunday?
>
> *Nobody answered. Alex dug out a second laptop running something no one else recognized. Jordan opened a borrowed department Mac. Maya was already typing. None of them looked at each other while adding Sundays at nine.*
>
> <img src="images/story/calendar-maya.svg" width="360" alt="Maya: Calendar on her Mac: Coffee, Sundays 9:00 AM, repeats weekly">
>
> <img src="images/story/calendar-alex.svg" width="360" alt="Alex: something on Linux: Coffee, Sundays 9:00 AM, repeats weekly">
>
> <img src="images/story/calendar-jordan.svg" width="360" alt="Jordan: Outlook on a Mac: Coffee, Sundays 9:00 AM, repeats weekly">
>
> [← Previous](Architecture) · **[Next chapter →](UniFi-Gateway)**
<!-- /quip -->

Periodic `uvpn check` without manual cron.

Full guide: [docs/deploy/scheduling.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/deploy/scheduling.md)

## Linux (systemd)

```bash
sudo bash src/deploy/linux/install-systemd.sh
```

- Timer interval: 5 minutes
- Config: `/etc/uvpn/config.json`

## macOS (LaunchAgent)

```bash
bash src/deploy/macos/install-launchagent.sh
```

- Interval: 300 seconds
- Config: `~/Library/Application Support/uvpn/config.json`
- Logs: `~/Library/Logs/uvpn-check.log`

## Minimum poll interval

Project rule: never poll faster than **30 seconds**. Default engine interval: 300s.

## Status portal (separate service)

`uvpn check` via timer writes `state.json`; **`uvpn-statusd`** only reads redacted snapshots over HTTPS on private overlay.

```mermaid
flowchart LR
    TIMER[uvpn.timer] --> CHECK[uvpn check]
    CHECK --> ST[state.json]
    ST --> SD[uvpn-statusd]
```

Install: [Status Portal](Status-Portal) · Security: [Security](Security)
