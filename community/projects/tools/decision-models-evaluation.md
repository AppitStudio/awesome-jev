# Decision Models Evaluation by Pramodnm (samples and a 10-chapter course for using Jev as a router, guardrail and quality gate in front of LLM agents)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hands-on samples for evaluating System One decision models and combining them with LLM agents. The `jev/` module (originally published as Jev_Learning) is a FastAPI reference app: Jev answers intent Choice, safety Noul and complexity Score questions in one fan-out, a three-tier policy (auto at 0.85 or above, confirm from 0.50, review below) routes the request, Gemini specialists answer, and Jev grades the draft. It comes with runnable examples and a 10-chapter course. A separate `laya/` module does the same with the open Laya classifier; a Microsoft module is planned.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Pramodnm/decision-models-evaluation) |
| Maintainer | [Pramodnm](https://github.com/Pramodnm). Independently curated. |
| Format | Python samples (FastAPI) and course notes |
| Requirements | Python 3.10+; a TypeSafe or OpenRouter key for Jev; a Gemini key for the specialist agents. |
| License | [MIT](https://github.com/Pramodnm/decision-models-evaluation/blob/814272a16f04f5287834b8f223628179556eb4d7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/app/jev_client.py`](https://github.com/Pramodnm/decision-models-evaluation/blob/814272a16f04f5287834b8f223628179556eb4d7/jev/app/jev_client.py) at the pinned commit. |

## When to use

- Developers learning where a decision model fits around an LLM agent, with a course to follow.
- Mismatch: a benchmark you can quote; accuracy and latency figures are the author's own.

## How it works

`jev/app/jev_client.py` sends the routing, safety and grading questions to `/v1/systemone` (TypeSafe directly or `typesafe/jev-router` through OpenRouter, by `base_url`). Integration evidence: [`jev/app/jev_client.py`](https://github.com/Pramodnm/decision-models-evaluation/blob/814272a16f04f5287834b8f223628179556eb4d7/jev/app/jev_client.py).

## Get started

Install the Jev module, set your keys, then run the first examples.

```sh
git clone https://github.com/Pramodnm/decision-models-evaluation && cd decision-models-evaluation/jev
pip install -r requirements.txt
cp .env.example .env   # TypeSafe/OpenRouter + Gemini keys
python examples/01_jev_primitives.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev module README: [github.com/Pramodnm/decision-models-evaluation/tree/main/jev](https://github.com/Pramodnm/decision-models-evaluation/tree/main/jev)

## Limits and data handling

User messages and drafts go to TypeSafe (or OpenRouter) and Gemini.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 814272a16f04](https://github.com/Pramodnm/decision-models-evaluation/tree/814272a16f04f5287834b8f223628179556eb4d7). Inspected the README, LICENSE and `jev/app/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
