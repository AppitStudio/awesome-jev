# Jev as a Routing Signal by Prithvi Seshadri and Keshav Balaji (UPenn study of calibration vs discrimination in cascade routing)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Paper, code, slides and an interactive demo studying Jev's confidence as the escalation signal in cascade routers, on 2,000 queries from seven benchmarks with precomputed answers from 13 models. Findings: on hard queries general-purpose confidence (Jev, OpenAI's decisions model, a chat model) is near chance whether calibrated or not; next to OpenAI's decisions model Jev was not better calibrated but discriminated better; no router beat the best single model on the overall cost-accuracy curve. Every table and figure regenerates from committed scores without API keys.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/prith27/jev-routing) |
| Maintainer | Prithvi Seshadri and Keshav Balaji, University of Pennsylvania ([prith27](https://github.com/prith27)). Independently curated. |
| Format | Python research repo (Makefile) + paper and demo |
| Requirements | Python 3.11; no keys to reproduce from committed scores; an OpenRouter key to re-score with Jev. |
| License | [MIT](https://github.com/prith27/jev-routing/blob/642fcf41be72eaa91afea33aa4c81e8b90faee68/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/scorers/jev.py`](https://github.com/prith27/jev-routing/blob/642fcf41be72eaa91afea33aa4c81e8b90faee68/src/scorers/jev.py) at the pinned commit. |

## When to use

- Researchers and engineers deciding whether a confidence score can drive model escalation.
- Mismatch: a drop-in production router.

## How it works

`src/scorers/jev.py` posts each query to OpenRouter's Decisions endpoint with `typesafe/jev-1.13` and records answers, usage and spend in a cache. Integration evidence: [`src/scorers/jev.py`](https://github.com/prith27/jev-routing/blob/642fcf41be72eaa91afea33aa4c81e8b90faee68/src/scorers/jev.py).

## Get started

Set up, fetch the benchmark data and regenerate the analysis.

```sh
git clone https://github.com/prith27/jev-routing && cd jev-routing
make setup
make data
make analyze   # tables and figures from committed scores, no API keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Interactive demo: [jev-routing-demo-dun.vercel.app](https://jev-routing-demo-dun.vercel.app)
- Paper (PDF): [github.com/prith27/jev-routing/blob/main/paper/main.pdf](https://github.com/prith27/jev-routing/blob/main/paper/main.pdf)

## Limits and data handling

Re-scoring sends benchmark queries to OpenRouter. Conclusions are the authors' own and apply to their benchmark mix.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 642fcf41be72](https://github.com/prith27/jev-routing/tree/642fcf41be72eaa91afea33aa4c81e8b90faee68). Inspected the README, LICENSE and `src/scorers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
