# Sayhop

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Voice-controlled desktop assistant for Linux and macOS where TypeSafe Jev chooses which on-screen element to click or type into.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lothesito/sayhop) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/lothesito/sayhop](https://github.com/lothesito/sayhop) — source repository; run from source. |
| Pricing and access | Free to build from source (MIT). Models run at remote providers by default; provide your own OpenRouter key or another supported provider and pay for usage. Checked 2026-12-29. |
| Jev evidence | [agent/engine/models.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/models.py), [agent/engine/choose.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/choose.py), [agent/engine/risk.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/risk.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [lothesito](https://github.com/lothesito). Independently curated. |
| Format | Desktop voice assistant (Go, Python), MIT |
| Platform and availability | Linux with niri, sway or Hyprland on Wayland, and macOS 15+ on Apple silicon; early-stage software built from source; English and Spanish. |
| Jev's role | Central feature. Sayhop's default decision model is typesafe/jev-1.16 through OpenRouter; Jev picks an element or a reason not to act and rates risky buttons. Other models transcribe speech, read screenshots and plan when Jev is unsure. |
| Requirements | Go 1.26+, Node 22+, Python 3.11+ and the platform tools listed upstream; OPENROUTER_API_KEY or another configured provider; microphone, screen and accessibility permissions on macOS. |
| License | [MIT](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/LICENSE) |

## When to use

- You want to operate desktop applications by speaking, across many programs rather than one browser.
- You need accessibility-oriented voice control and are comfortable building an early-stage project.

## How it works

Speech is transcribed and the focused window's accessibility tree becomes a list of elements. Jev chooses among them, and Sayhop clicks or types. For a risky button it asks Jev whether you requested exactly that action and otherwise asks you. An invalid, missing or uncertain answer hands control to a planner model.

## Get started

Install the prerequisites for your platform, then build and start it:

```sh
git clone https://github.com/lothesito/sayhop
cd sayhop
./sayhop setup
sayhop start
```

Setup asks for your OpenRouter key. Hold Ctrl + Space to give a live spoken order, which sends data to your providers; press Esc twice to stop.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/README.md)
- Jev integration: [agent/engine/models.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/models.py)
- Jev integration: [agent/engine/choose.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/choose.py)
- Jev integration: [agent/engine/risk.py](https://github.com/lothesito/sayhop/blob/4d36836dd40574a013589f259c5050d813eb6659/agent/engine/risk.py)

## Limits and data handling

The author reports very limited use by people, only on Linux; spoken orders on macOS had not been tried by a person at review time. While the microphone is open, audio and window content, which may include private text, go to the configured providers. Sayhop controls the real desktop and its checks do not guarantee correct actions.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 4d36836dd405](https://github.com/lothesito/sayhop/tree/4d36836dd40574a013589f259c5050d813eb6659). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
