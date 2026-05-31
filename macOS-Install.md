# macOS install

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
