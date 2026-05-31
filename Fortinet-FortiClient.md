# Fortinet FortiClient

**Full guide (repo):** [fortinet-forticlient.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/fortinet-forticlient.md)

**vpn_type:** `fortinet` | **Pinned:** FortiClient 7.4.x

## Diagrams

```mermaid
flowchart TD
    forticlient vpn --> status
    status --> uvpn
```

## Summary

Linux: `forticlient vpn status`. Windows: `FortiVPN.exe --cli --status`. Fixture-validated 7.x output.

```json
{ "vpn_type": "fortinet", "fortinet_binary": "/opt/forticlient/fortivpn" }
```

See [Adapter Version Matrix](Adapter-Version-Matrix).
