# Parley by Eirik Albrektsen (voice line to your running Claude Code sessions, where Jev decides what needs you and when to interrupt)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Local web app plus voice agent for people running several Claude Code sessions at once. It reads the transcripts Claude Code already writes, tells you on a call which sessions are blocked, waiting on an approval or done, relays what you say to the right session, and puts diffs on screen instead of reading them aloud. Jev makes the judgment calls: triage when a session changes state, whether news is worth interrupting the conversation, and whether an instruction should go through, get a clarifying question or get pushed back (for example a destructive command when tests fail). Every decision shows in the UI with its probabilities; without a Jev key it falls back to labelled heuristics. Approvals need an explicit yes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Eirikalb/parley) |
| Maintainer | [Eirik Albrektsen (Eirikalb)](https://github.com/Eirikalb). Independently curated. |
| Format | Python server + web app (run from a checkout with `uv`) |
| Requirements | uv, Node.js 20+, Claude Code installed and logged in, LiveKit (local dev server or LiveKit Cloud), a Gemini API key for the voice; optional TypeSafe API key for Jev decisions. |
| License | [MIT](https://github.com/Eirikalb/parley/blob/e5292076df8d89a546a7b35fec0cf25e1ceb4165/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/parley/jev/client.py`](https://github.com/Eirikalb/parley/blob/e5292076df8d89a546a7b35fec0cf25e1ceb4165/src/parley/jev/client.py) at the pinned commit. |

## When to use

- Developers juggling several Claude Code sessions who want a spoken brief and careful voice approvals.
- Mismatch: a single session in a terminal; it adds a voice stack (LiveKit, Gemini Live).

## How it works

`src/parley/jev/client.py` posts state and typed questions to `https://api.typesafe.ai/v1/systemone` with `jev-latest`; thresholds and hard rules live in `src/parley/jev/decisions.py`. Integration evidence: [`src/parley/jev/client.py`](https://github.com/Eirikalb/parley/blob/e5292076df8d89a546a7b35fec0cf25e1ceb4165/src/parley/jev/client.py).

## Get started

Clone and start it against your real sessions, or in demo mode with scripted sessions.

```sh
git clone https://github.com/Eirikalb/parley && cd parley
uv run parley up --demo   # scripted sessions, nothing real touched
uv run parley up          # your real Claude Code sessions
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README walkthrough: [github.com/Eirikalb/parley#readme](https://github.com/Eirikalb/parley#readme)

## Limits and data handling

Session state, transcripts and instructions go to TypeSafe (decisions) and Google Gemini (voice). Reads `~/.claude/projects`. Slack (Viktor) support is experimental.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit e5292076df8d](https://github.com/Eirikalb/parley/tree/e5292076df8d89a546a7b35fec0cf25e1ceb4165). Inspected the README, LICENSE and `src/parley/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
