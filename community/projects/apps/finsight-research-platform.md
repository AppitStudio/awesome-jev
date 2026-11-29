# FinSight by Meesam Raza (financial research and investment-learning platform where LLM agents reason, Jev checks claims and code computes)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted research and investment-education platform: LangGraph agents gather and synthesise research, Jev answers predefined typed questions that validate claims, flag cognitive biases, score confidence and enforce regulatory boundaries, and deterministic code does the portfolio maths and simulations, all in a Next.js interface with live updates. It has no broker connection, holds no assets and says it is not investment advice.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RavonHart/FinSight) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/RavonHart/FinSight#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build with Docker Compose; you supply OpenAI and TypeSafe keys. Checked 2026-11-30. |
| Jev evidence | [`apps/api/app/jev/client.py`](https://github.com/RavonHart/FinSight/blob/449e658f60054bdbfc12fd48c1216e66441fca28/apps/api/app/jev/client.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Meesam Raza](https://github.com/RavonHart). Independently curated. |
| Format | Python (FastAPI) + TypeScript (Next.js) web app |
| Platform and availability | Self-hosted web app (Next.js + FastAPI + Celery, Docker Compose). |
| Jev's role | Jev evaluates research claims and guardrails with calibrated probabilities; LLMs write, code computes. |
| Requirements | Docker; an OpenAI API key and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Learners and developers exploring multi-agent financial research with typed validation steps.
- Mismatch: investment advice or trading; it executes no transactions and is not financial advice.

## How it works

`apps/api/app/jev/client.py` posts states and predefined typed questions to `{JEV_BASE_URL}/systemone` (default `https://api.typesafe.ai/v1`) and returns probabilities and confidence to the agent graph. Integration evidence: [`apps/api/app/jev/client.py`](https://github.com/RavonHart/FinSight/blob/449e658f60054bdbfc12fd48c1216e66441fca28/apps/api/app/jev/client.py).

## Get started

Clone, add your keys to `.env` and start the stack with Docker Compose.

```sh
git clone https://github.com/RavonHart/FinSight && cd FinSight
cp .env.example .env   # OPENAI_API_KEY, JEV_API_KEY
docker compose up --build -d   # web on :3000, API on :8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README architecture: [github.com/RavonHart/FinSight#readme](https://github.com/RavonHart/FinSight#readme)

## Limits and data handling

Research prompts and portfolio context go to OpenAI and TypeSafe. Educational and simulation use only; not investment advice. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 449e658f6005](https://github.com/RavonHart/FinSight/tree/449e658f60054bdbfc12fd48c1216e66441fca28). Inspected the README, licence status (no licence file) and `apps/api/app/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
