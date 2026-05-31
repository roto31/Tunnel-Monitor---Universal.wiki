# IPsec IKEv2

**Full guide (repo):** [ipsec-ikev2.md](https://github.com/roto1231/Tunnel-Monitor---Universal/blob/main/docs/vpn-solutions/ipsec-ikev2.md)

**vpn_type:** `ipsec` or `ikev2`

Incorporated material: strongSwan swanctl reference + RFC 7296/4301 context (reworded).

## Diagrams

```mermaid
flowchart LR
    swanctl --> charon
    charon <-->|CHILD_SA| Peer
```

## Summary

Monitor with `swanctl --list-sas`. IKE up without CHILD SA or without working routes still fails probes.

```json
{ "vpn_type": "ipsec", "ipsec_tool": "swanctl", "remote_lan_ip": "192.168.1.1" }
```
