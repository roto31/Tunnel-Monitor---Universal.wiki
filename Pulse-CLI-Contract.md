# Pulse CLI Contract

Production Pulse adapter validation criteria (v1.0.0).

Full document: [docs/architecture/pulse-cli-contract.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/pulse-cli-contract.md)

## Requirements

1. Documented command: `pulselauncher status` or `PulseClient.sh status`
2. Vendor admin guide reference (Ivanti Secure Access)
3. Fixture variants parse correctly: connected, disconnected, error

## Not sufficient for Pulse production

`vpn_type: generic` alone — reachability probes do not replace CLI validation for the Pulse adapter.

## Implementation

- Parser: `src/uvpn/adapters/cli_parse.py` — `parse_pulse_status()`
- Tests: `tests/test_adapters_enterprise.py`
