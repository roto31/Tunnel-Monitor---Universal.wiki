# Adapter Version Matrix

<!-- quip -->
> 💬 **alex.freelance:** Size isn't everything. Version is.
<!-- /quip -->

Enterprise adapter supported client builds for **uvpn v1.0.0**.

Full document: [docs/architecture/adapter-version-matrix.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/architecture/adapter-version-matrix.md)

## Summary

| Vendor | CLI surface | Unsupported hosts |
|--------|-------------|-------------------|
| GlobalProtect | `gpctl show status` | No gpctl → `supported=False`, use `generic` |
| FortiClient 7.x | `fortivpn vpn status` | Unrecognized CLI → `supported=False` |
| Pulse / Ivanti 22.x | `pulselauncher status` | No wrapper → `supported=False` |

## Validation

Fixtures in `tests/fixtures/adapters/` sourced from **vendor documentation excerpts only** (no lab).

Labels: **fixture-validated** + **documented-at**.
