# macOS install

<!-- quip -->
> ☕ **Chapter 3 of 18: Top of the screen**
>
> **Maya:** I moved my chair. I can't see your menu bar from over there.
>
> **Alex:** I can send a screenshot.
>
> **Maya:** I moved my *chair*, Alex.
>
> **Alex:** Oh, is it the sun? We can swap.
>
> 📱 *Sam, by text:* It is not the sun.
>
> *Their elbows were an inch apart. One of them had noticed to the millimeter.*
>
> *Maya crossed her legs, then crossed them the other way.*
>
> [← Previous](Getting-Started) · **[Next chapter →](Palo-Alto-GlobalProtect)**
<!-- /quip -->

Full guide: [docs/platform-macos/installation.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/platform-macos/installation.md)

## Quick install

```bash
cd Tunnel-Monitor---Universal
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
sudo ln -sf "$(pwd)/scripts/uvpn" /usr/local/bin/uvpn
uvpn init-config
```

## Menu bar app

```bash
cd src/gui-macos/UniversalVPNMonitor && swift build -c release
```

See [macOS GUI](macOS-GUI).

## LaunchAgent (periodic checks)

```bash
bash src/deploy/macos/install-launchagent.sh
```

See [Scheduling](Scheduling).

## Cisco AnyConnect

Set `vpn_type` to `cisco_anyconnect` and `cisco_vpn_binary` to the Secure Client path. See [Cisco AnyConnect](Cisco-AnyConnect) incorporated guide.
