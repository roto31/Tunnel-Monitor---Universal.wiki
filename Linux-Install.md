# Linux install

Full guide: [docs/platform-linux/installation.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/platform-linux/installation.md)

## Quick install

```bash
cd Tunnel-Monitor---Universal
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,linux-gui]"
sudo ln -sf "$(pwd)/scripts/uvpn" /usr/local/bin/uvpn
uvpn init-config
```

## systemd timer

```bash
sudo bash src/deploy/linux/install-systemd.sh
```

See [Scheduling](Scheduling).

## GUI packages

| Distro | Command |
|--------|---------|
| Ubuntu/Debian | `apt install python3-gi gir1.2-gtk-4.0` |
| Fedora | `dnf install python3-gobject gtk4` |

No GUI? Use [Universal Terminal TUI](Universal-Terminal-TUI).
