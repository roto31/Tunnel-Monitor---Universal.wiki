# Palo Alto GlobalProtect

**Full guide (repo):** [palo-alto-globalprotect.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/palo-alto-globalprotect.md)

**vpn_type:** `globalprotect` | **Pinned:** GP 6.x

## Diagrams

```mermaid
flowchart LR
    GPApp --> Portal --> Gateway
    uvpn -->|gpctl show status| GPApp
```

## Summary

Default uvpn: `gpctl show status`. Linux 6.x may use `globalprotect show --status` — set `globalprotect_binary`.

```json
{ "vpn_type": "globalprotect", "globalprotect_binary": ".../gpctl" }
```

See [Adapter Version Matrix](Adapter-Version-Matrix).
