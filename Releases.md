# Releases

<!-- quip -->
> ☕ **Chapter 18 of 18: The one nobody scheduled**
>
> *Alex was gone long enough for the ice to melt. He came back pink, composed and unable to look at the jacket. Nobody asked. Everybody wondered.*
>
> *By closing time the cups were stacked and nobody had moved. Maya was flushed, wide awake and thoroughly listened to.*
>
> **Maya:** I've had all of your attention all day and I want it again. All three of you. I'm not choosing.
>
> **Jordan:** Is this a hint?
>
> **Maya:** No, Jordan. This is me saying it.
>
> *Silence. Then Alex shut the laptop. All the way. Looked right at her.*
>
> "I got that one," said Alex. "I got it the first time you moved your chair. I just didn't want to get it wrong."
>
> *Maya, never once short of words, had none.*
>
> *Jordan did not move from his seat. He had said he did not give up after three days, and this had been one.*
>
> *She opened the Sunday invite and made it four seats. She pushed the empty one out with her foot and did not look two tables over.*
>
> *Sam, who only ever watched, looked at the chair for a long time. Then he picked up his cup and sat down in it. His Sundays had been open long enough.*
>
> "For the record," he said, "I'm still directing."
>
> "Then direct," said Maya. "Slowly."
>
> *At home that night the drawer was still a perfectly good plan. For the first time it was only one of them, and she lay awake replaying four words.*
>
> **The End.** Until the next release.
>
> <img src="images/story/calendar-invite.svg" width="360" alt="New event: Coffee. Sundays, 9:00 AM. Repeats weekly.. Four seats. Four invited.. Updated by Maya">
>
> [← Previous](Troubleshooting-Universal) · [Start over](Home) · **[Afterword: what we took out →](Security)**
<!-- /quip -->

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
