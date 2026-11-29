# Linux GUI

<!-- quip -->
> 💬 **jordan.thesis:** Buttons. Labeled ones. Even I can't miss these.
<!-- /quip -->

GTK4 native GUI with tkinter fallback.

```bash
pip install -e ".[dev,linux-gui]"
python3 src/gui-linux/uvpn_gui.py
```

Packages: `python3-gi`, `gir1.2-gtk-4.0` (Debian/Ubuntu) or `python3-gobject gtk4` (Fedora).

## Actions (v1.0)

Status, Statistics, Logs, Diagnostics tabs plus **Explain**, **Preflight**, and **Adapters** buttons — same capabilities as CLI via MonitorAPI.

See [docs/platform-linux/gui-setup.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/platform-linux/gui-setup.md).
