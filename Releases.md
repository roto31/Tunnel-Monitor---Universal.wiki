# Releases

## uvpn (Universal product)

| Version | Tag | Status | Notes |
|---------|-----|--------|-------|
| **1.0.0** | `uvpn-v1.0.0` | **Production** | Enterprise adapters (fixture-validated), scheduling units, GUI CLI parity |
| 0.2.0 | `uvpn-v0.2.0` | Pre-release | MonitorAPI, enterprise stubs, Liquid Glass scaffold |
| 0.1.0 | `uvpn-v0.1.0` | Pre-release | Python engine, core adapters, CLI/TUI/GTK/Swift |

Install from source — see [Getting Started](Getting-Started).

### Release a new version

1. Update `CHANGELOG.md` and `pyproject.toml`.
2. Run `pytest -q` and Swift build (see [RELEASING.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/RELEASING.md)).
3. Tag and push:

```bash
git tag uvpn-v1.0.0
git push origin uvpn-v1.0.0
```

CI workflow `.github/workflows/uvpn-release.yml` creates the GitHub Release and attaches the Swift binary.

[GitHub Releases](https://github.com/roto31/Tunnel-Monitor---Universal/releases)

## Legacy bash macOS

Pre-uvpn `.pkg` / `.app.zip`: [Releases Legacy](Releases-Legacy)

Tags `v2.0.x` build from `legacy/Public/`.
