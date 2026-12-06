# Living Hermes by Henoc de Jesus Ferreira Farias (an always-on proactivity plugin for Hermes Agent that watches your tools for changes and asks Jev whether each one is worth waking the agent for)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes Agent v0.22+ plugin that makes the agent proactive. It detects the MCP servers and tools you have connected, compiles read-only probes once and polls them for changes without any LLM calls. New signals are packed into a short context and sent to Jev, which triages them and checks a per-category autonomy policy; only when Jev approves does the full Hermes agent investigate, report back over your connected channels or act, with an audit log. It starts in a shadow mode that only records what it would have done.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/henocdejesusferreirafarias/living-hermes) |
| Maintainer | [Henoc de Jesus Ferreira Farias](https://github.com/henocdejesusferreirafarias). Independently curated. |
| Format | Python Hermes Agent plugin with CLI commands and tests |
| Requirements | Hermes Agent v0.22+ and optionally a TypeSafe API key (it falls back to built-in rules when none is set). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`living_hermes/decision/jev_engine.py`](https://github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/living_hermes/decision/jev_engine.py) at the pinned commit. |

## When to use

- Hermes users who want the agent to notice changes in their connected tools and follow up on its own, with a cheap filter before the expensive model runs.
- Mismatch: setups where the agent must never act unprompted; keep it in shadow mode or skip it.

## How it works

`living_hermes/decision/jev_engine.py` posts packed context (up to 1,500 characters) with choice, score and noul questions to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`), and the policy layer only wakes the full agent when the answers clear its thresholds. Integration evidence: [`living_hermes/decision/jev_engine.py`](https://github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/living_hermes/decision/jev_engine.py).

## Get started

Install and enable the plugin in Hermes, add your TypeSafe key to `~/.hermes/.env`, run setup in shadow mode and switch to live when you are happy.

```sh
git clone https://github.com/henocdejesusferreirafarias/living-hermes.git
hermes plugins install ./living-hermes && hermes plugins enable living-hermes
hermes living setup
hermes living shadow     # records decisions only
hermes living mode live  # when ready
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decision and policy tests: [github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/tests/test_decision_and_policy.py](https://github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/tests/test_decision_and_policy.py)
- Plugin manifest: [github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/plugin.yaml](https://github.com/henocdejesusferreirafarias/living-hermes/blob/2b7403825251771a041d6f0431a1df5fb47d465e/plugin.yaml)

## Limits and data handling

Packed signal context goes to TypeSafe with your key. In live mode the agent can act on its own within the configured policy, so review it in shadow mode first. The project is new and the README is brief. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 2b7403825251](https://github.com/henocdejesusferreirafarias/living-hermes/tree/2b7403825251771a041d6f0431a1df5fb47d465e). Inspected the README, the repository root (no licence file) and `living_hermes/decision/jev_engine.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
