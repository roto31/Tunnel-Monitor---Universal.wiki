> **Canonical source:** [docs/security/README.md](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/security/README.md) — sync via `python3 scripts/sync-wiki-all.py`.

---

# uvpn security documentation

<!-- quip -->
> 🔒 **Under the covers: what we took out of the main story**
>
> 💭 *Under these covers: nothing gets in without a token. The whole group finds that reassuring. One of them finds it a little thrilling.*
>
> 💭 *Security is what runs where nobody can see it. So are these: what each of them was thinking while adjusting, standing up and going to take a break. Thoughts only.*
>
> [← Previous](Releases) · **[Next →](Security-macOS-Hardening)**
<!-- /quip -->

Optional **read-only status portal** (`uvpn-statusd`) for private overlay access (LAN, Tailscale, site VPN). Disabled by default; install `[portal]` extra only when needed.

| Document | Purpose |
|----------|---------|
| [nist-portal-architecture.md](Security-NIST-Architecture) | NIST CSF 2.0, SP 800-53 Rev 5 Moderate mapping, SP 800-52 Rev 2 TLS |
| [threat-model.md](Security-Threat-Model) | STRIDE threat model (macOS/Linux) |
| [ctm-portal.csv](https://github.com/roto31/Tunnel-Monitor---Universal/blob/main/docs/security/ctm-portal.csv) | Control Traceability Matrix template |
| [verification.md](Security-Verification) | Audit cadence, testssl, CI evidence |
| [host-hardening-linux.md](Security-Linux-Hardening) | systemd, nftables, file permissions |
| [host-hardening-macos.md](Security-macOS-Hardening) | LaunchAgent, pf notes |

Deploy: [status-portal.md](Status-Portal)

Wiki: `python3 scripts/sync-wiki-all.py` from repo root.
