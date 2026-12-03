# FlowPilot by Rohit (Windows 11 command palette for typed or dictated desktop tasks; Jev picks which on-screen control to use)

[All projects](../README.md) · [Windows apps](README.md#windows-apps)

Press Ctrl+Alt+Space, type or dictate a task ("reduce the brightness", "copy folder notes from Desktop to Documents") and FlowPilot carries it out and checks the result on your real screen. Everyday commands run locally without a key. For app and browser tasks it reads the screen with UI Automation and Windows OCR, builds a numbered menu of safe options and asks Jev to pick one ID; an opt-in Jev 1.14 image mode can point at a target in a screenshot. Codex or Antigravity can plan multi-step tasks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rohitrppatil9188/FlowPilot) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/rohitrppatil9188/FlowPilot#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT/Apache-2.0 source build; BYOK TypeSafe costs. The README mentions a Releases installer, but no release was published when checked on 2026-12-03. |
| Jev evidence | [`src/flowpilot/jev_vision.py`](https://github.com/rohitrppatil9188/FlowPilot/blob/8349fdf39032e8048f36dadf8c50499f13c71d63/src/flowpilot/jev_vision.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Rohit (rohitrppatil9188)](https://github.com/rohitrppatil9188). Independently curated. |
| Format | Python desktop app (Windows) |
| Platform and availability | Windows 11 desktop (tray app; start from the repo's .cmd launcher). |
| Jev's role | Picks one option from the numbered list of on-screen controls (or a box on a screenshot) for each step; it never executes input itself. |
| Requirements | Windows 11; Python is set up by the launcher on first run; a TypeSafe key for smart UI and browser selection; optional Codex/Antigravity and Wispr Flow. |
| License | [MIT OR Apache-2.0](https://github.com/rohitrppatil9188/FlowPilot/blob/8349fdf39032e8048f36dadf8c50499f13c71d63/LICENSE) |

## When to use

- Windows users who want natural-language control of settings, files and apps, with each step verified.
- Mismatch: macOS or Linux; it relies on Windows UI Automation and OCR.

## How it works

`src/flowpilot/visual_targets.py` sends the numbered option list to `POST /v1/systemone` as a choice; `src/flowpilot/jev_vision.py` is the opt-in image/Noul/Box transport that keeps pixels out of traces and maps the box back to screen coordinates. Integration evidence: [`src/flowpilot/jev_vision.py`](https://github.com/rohitrppatil9188/FlowPilot/blob/8349fdf39032e8048f36dadf8c50499f13c71d63/src/flowpilot/jev_vision.py).

## Get started

Download or clone the repo and double-click the launcher; the wizard asks for your key.

```sh
git clone https://github.com/rohitrppatil9188/FlowPilot && cd FlowPilot
# double-click "Start FlowPilot.cmd" (first run sets up Python)
# Welcome Wizard: paste TypeSafe key -> Test Connection
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Changelog: [github.com/rohitrppatil9188/FlowPilot/blob/main/CHANGELOG.md](https://github.com/rohitrppatil9188/FlowPilot/blob/main/CHANGELOG.md)

## Limits and data handling

For smart selection, labels of on-screen controls (and screenshots in image mode, when you allow it) go to TypeSafe. Local commands send nothing. Planner tasks also send context to Codex or Antigravity.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 8349fdf39032](https://github.com/rohitrppatil9188/FlowPilot/tree/8349fdf39032e8048f36dadf8c50499f13c71d63). Inspected the README, LICENSE and `src/flowpilot/jev_vision.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
