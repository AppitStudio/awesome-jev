# Counter by mohamedAtoui (live demo comparing Jev and GPT-5.6 Luna on turning dashboard requests into chart settings)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Local web demo: type a dashboard request such as "show revenue by country as a bar chart" and see how Jev and GPT-5.6 Luna each interpret it against the same simulated store data, with response time and estimated cost side by side. The models only choose the metric, grouping, filters, time window and chart type; Python computes the values and React draws the chart, so neither model sees store records or writes UI code. A Details view shows each model's choices and Jev's probabilities. It does not measure accuracy or name a winner.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mohamedAtoui/Jev-project) |
| Maintainer | [mohamedAtoui](https://github.com/mohamedAtoui). Independently curated. |
| Format | Python (FastAPI) + React/TypeScript web app |
| Requirements | Python 3.12, uv, Node.js 22.12+; a TypeSafe and an OpenAI API key (the simulated store runs without keys). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/live_dashboard/providers.py`](https://github.com/mohamedAtoui/Jev-project/blob/38e598f36818ef769014768d04d8d63c8c7338e4/src/live_dashboard/providers.py) at the pinned commit. |

## When to use

- Developers weighing a typed decision model against a general LLM for controlling an existing UI.
- Mismatch: an accuracy benchmark; it compares single requests only.

## How it works

`src/live_dashboard/providers.py` sends batched Choice and Noul questions to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0`, next to a strict-JSON request to OpenAI. Integration evidence: [`src/live_dashboard/providers.py`](https://github.com/mohamedAtoui/Jev-project/blob/38e598f36818ef769014768d04d8d63c8c7338e4/src/live_dashboard/providers.py).

## Get started

Copy the env file, add both keys and start the app.

```sh
git clone https://github.com/mohamedAtoui/Jev-project && cd Jev-project
cp -n .env.example .env   # TYPESAFE_API_KEY, OPENAI_API_KEY
uv run --locked store-live   # http://127.0.0.1:8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Comparison screenshot: [github.com/mohamedAtoui/Jev-project/blob/main/docs/images/comparison.png](https://github.com/mohamedAtoui/Jev-project/blob/main/docs/images/comparison.png)

## Limits and data handling

Each Compare makes two paid requests; a $1 cumulative spending guard uses estimates and is not a provider billing cap. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 38e598f36818](https://github.com/mohamedAtoui/Jev-project/tree/38e598f36818ef769014768d04d8d63c8c7338e4). Inspected the README, licence status (no licence file) and `src/live_dashboard/providers.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
