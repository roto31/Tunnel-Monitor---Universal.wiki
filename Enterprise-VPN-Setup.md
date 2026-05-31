# Enterprise VPN setup (uvpn)

Incorporated product guides (reworded, no vendor URLs):

| Product | Wiki | Repo |
|---------|------|------|
| FortiClient | [Fortinet FortiClient](Fortinet-FortiClient) | fortinet-forticlient.md |
| GlobalProtect | [Palo Alto GlobalProtect](Palo-Alto-GlobalProtect) | palo-alto-globalprotect.md |
| Pulse / Ivanti | [Pulse Ivanti](Pulse-Ivanti) | pulse-ivanti.md |
| Cisco Secure Client | [Cisco AnyConnect](Cisco-AnyConnect) | cisco-anyconnect.md |

## Deployment

1. [Getting Started](Getting-Started)
2. Set matching `vpn_type` (not `generic` when CLI exists)
3. [Scheduling](Scheduling) for periodic `uvpn check`

```bash
uvpn preflight && uvpn check && uvpn explain
```

Legacy bash enterprise patterns: [Legacy Overview](Legacy-Overview).
