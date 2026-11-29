> **Canonical source:** [docs/wiki/CLI.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/wiki/CLI.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# CLI

<!-- quip -->
> 💬 **alex.freelance:** For people who like to be hands-on.
>
> 💬 **maya_ships_it:** Is that an offer or a feature?
>
> 💬 **alex.freelance:** ...It's a terminal.
<!-- /quip -->

Full guide: [docs/platform-linux/cli-usage.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/platform-linux/cli-usage.md)

## Commands

```bash
uvpn init-config
uvpn preflight
uvpn check
uvpn status
uvpn statistics    # alias: stats
uvpn logs
uvpn diagnostics
uvpn explain
uvpn adapters
```

## Wrapper

```bash
bash scripts/uvpn check
```

Uses `.venv` Python when present.

<!-- quip -->
> 💬 **alex.freelance:** It tells you how it went. No guessing. I wish people did that.
<!-- /quip -->

## Exit codes

- `check` returns 1 when diagnosis is not HEALTHY (expected for monitoring scripts).

## Status portal (optional)

```bash
pip install -e ".[portal]"
uvpn-statusd   # requires UVPN_STATUS_TOKEN_FILE — see Status Portal
```

HTTP API mirrors `status` / `diagnostics` with DLP redaction; does not run `check`. Security: [Security](Security).
