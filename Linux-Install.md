# Linux install

<!-- quip -->
> ☕ **Chapter 10 of 18: Translation services**
>
> **Maya:** Jordan, tell Alex what I meant by "I like a thorough install."
>
> **Jordan:** She wants all the dependencies.
>
> 📱 *Sam, by text:* Wrong. Try again.
>
> **Jordan:** She wants... someone who doesn't skip steps?
>
> **Maya:** *Better.*
>
> **Jordan:** Wait. Was the Pulse thing also this?
>
> 📱 *Sam, by text:* There it is.
>
> *Maya stood. "I need a minute." It was nine. She came back with her hair redone, damp wrists, the jacket still zipped and a very calm face.*
>
> **Alex:** Was there a line?
>
> **Maya:** No line. I just didn't rush.
>
> **Jordan:** ...Oh.
>
> [← Previous](Troubleshooting-Pulse-Ivanti) · **[Next chapter →](Fortinet-FortiClient)**
<!-- /quip -->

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
