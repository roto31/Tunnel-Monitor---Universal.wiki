# Pulse CLI Contract

**Full spec:** [docs/architecture/pulse-cli-contract.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/pulse-cli-contract.md)

## Vendor sources (working links)

| Document | URL |
|----------|-----|
| Ivanti Product Help | https://help.ivanti.com/ps/ |
| CLI launcher (22.x) | https://help.ivanti.com/ps/help/en_US/ISAC/22.X/ag-22.X/cli_launcher.htm |
| Linux CLI QSG | https://help.ivanti.com/ps/help/en_US/ISAC/vNow/linux-qsg/using-linux-client-command-line.htm |

**Retired:** `docs.pulsesecure.net` — do not link.

## Exit criteria

1. Documented command: `pulselauncher status`
2. Pinned Ivanti admin guide (links above)
3. Fixtures: connected, disconnected, error

## Not sufficient

`vpn_type: generic` alone for Pulse production adapter.

## Implementation

- Parser: `src/uvpn/adapters/cli_parse.py`
- Tests: `tests/test_adapters_enterprise.py`
