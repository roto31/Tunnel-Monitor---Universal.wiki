# Plugin development guide

<!-- quip -->
> 💬 **alex.freelance:** Build your own adapter. Plug it in and see if we click.
<!-- /quip -->

[docs/architecture/plugin-adapters.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/plugin-adapters.md)

## Steps

1. Subclass `VpnAdapter` in `src/uvpn/adapters/`.
2. Implement `probe()` — never raise.
3. Optional: `collect_statistics()`, `collect_logs()`.
4. Register in `src/uvpn/adapters/registry.py`.
5. Document with **cited vendor sources** in `docs/architecture/research-vpn-platforms.md`.
6. Add `docs/vpn-solutions/<vendor>.md` and wiki page.

## Research gaps

If vendor CLI is not verifiable, mark adapter as **heuristic** and recommend `generic` for production.
