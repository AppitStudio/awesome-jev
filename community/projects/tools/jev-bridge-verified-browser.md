# jev-bridge by Yashwanth V (Jev drives the browser, your LLM verifies each round, and your agent takes over the same tab when Jev stalls)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A Python CLI and library around browser-use's jev-ultrafast. Jev is the fast driver for most steps; after every round an independent OpenAI-compatible model (plus your own free code checks) verifies whether the goal is met, and when Jev stalls the same Chrome tab is handed to an LLM or any CDP-speaking agent command, after which Jev resumes. The README reports two sample tasks at about 5–8 seconds and under $0.001 each.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yashwanth941v/jev-bridge) |
| Maintainer | [Yashwanth V](https://github.com/yashwanth941v). Independently curated. |
| Format | Python CLI + library |
| Requirements | Python 3.12 and uv; Chrome/Chromium with remote debugging (via browser-harness); `TYPESAFE_API_KEY`, `TEXT_MODEL_API_KEY` and `SUPERVISOR_API_KEY`. |
| License | [MIT](https://github.com/yashwanth941v/jev-bridge/blob/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_bridge/bridge.py`](https://github.com/yashwanth941v/jev-bridge/blob/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943/jev_bridge/bridge.py) at the pinned commit. |

## When to use

- Agent builders who want cheap, fast browser steps from Jev but do not want to trust its DONE without an independent check and a fallback.
- Mismatch: iframes, shadow roots, canvas, uploads and pop-ups; the README says those stay outside Jev's reach and need takeover.

## How it works

`jev_bridge/bridge.py` runs jev-ultrafast's agent (which calls TypeSafe's System One API) for a capped number of steps per round, `verify.py` runs code checks and then a supervisor model verdict, and `takeover.py` passes the tab's CDP target to your fallback agent. Integration evidence: [`jev_bridge/bridge.py`](https://github.com/yashwanth941v/jev-bridge/blob/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943/jev_bridge/bridge.py).

## Get started

Install into a uv virtualenv, add the three keys and run the doctor before a task.

```sh
git clone https://github.com/yashwanth941v/jev-bridge && cd jev-bridge
uv venv --python 3.12 && uv pip install -e .
cp .env.example .env   # TYPESAFE_API_KEY, TEXT_MODEL_API_KEY, SUPERVISOR_API_KEY
jev-bridge doctor
jev-bridge run --url "https://example.com" --goal "Open the IANA page"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent setup notes: [github.com/yashwanth941v/jev-bridge/blob/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943/AGENTS.md](https://github.com/yashwanth941v/jev-bridge/blob/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943/AGENTS.md)

## Limits and data handling

Page state goes to TypeSafe and to your verifier model each round; the browser is your own signed-in Chrome, so tasks act with your sessions. Version 0.1.0, first published 2026-12-05.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 12e176b7763e](https://github.com/yashwanth941v/jev-bridge/tree/12e176b7763e4d18be44a0b71ef1ec9f3ad3d943). Inspected the README, LICENSE and `jev_bridge/bridge.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
