# KevlerMMO by CMPM118-Jev-Team (Neural MMO fork where Jev picks each NPC agent's plan or action)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A student research fork of Neural MMO that adds an `llm_harness` for System One decision models: Jev picks a plan from a legal menu for each agent and is asked again only when the plan ends, the agent takes damage or ten ticks pass; a `direct` mode has it choose a legal action every tick for distillation. Every agent-tick is logged with the action, confidence, reward and token counts, and a dry-run mode needs no key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CMPM118-Jev-Team/KevlerMMO) |
| Maintainer | [CMPM118-Jev-Team](https://github.com/CMPM118-Jev-Team). Independently curated. |
| Format | Python research harness (Neural MMO) |
| Requirements | Python 3.10; the harness itself runs on CPU; `TYPESAFE_API_KEY` for live runs. The original Neural MMO training stack needs a GPU. |
| License | [MIT](https://github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/play_systemone.py`](https://github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/scripts/play_systemone.py) at the pinned commit. |

## When to use

- Researchers comparing decision-model NPC policies against scripted or RL agents in a multi-agent survival game.
- Mismatch: a ready-to-play game; this is a course research codebase.

## How it works

`scripts/play_systemone.py` drives agents through `llm_harness/`, whose stdlib client posts compiled observations and a legal plan or action menu to `https://api.typesafe.ai/v1/systemone` (`jev-latest` by default). Any server speaking the same API can be configured. Integration evidence: [`scripts/play_systemone.py`](https://github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/scripts/play_systemone.py).

## Get started

Try a dry run with no key, then a short live run.

```sh
python scripts/play_systemone.py --dry-run --show-state   # no API, no key
python scripts/play_systemone.py --agents 8 --ticks 100
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Harness overview: [github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/README.md](https://github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/README.md)
- System One client: [github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/llm_harness/systemone.py](https://github.com/CMPM118-Jev-Team/KevlerMMO/blob/7ad5d153a69fabb590b3ff2347307212e7098794/llm_harness/systemone.py)

## Limits and data handling

Game observations go to TypeSafe on each decision. Inherits Neural MMO's MIT licence (2021 Neural MMO). Class research project; results and policies are experimental.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 7ad5d153a69f](https://github.com/CMPM118-Jev-Team/KevlerMMO/tree/7ad5d153a69fabb590b3ff2347307212e7098794). Inspected the README, LICENSE status and `scripts/play_systemone.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
