# jev4net by Nicolas Flores (paper code benchmarking Jev and other decision models on network optimization problems against exact MILP optima and classical baselines)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Optimization track of a SystemOne evaluation (companion to the FCAPS benchmark fmbench). Problems such as traffic-engineering paths, link sleeping, VM and service-chain placement, controller placement and channel assignment are broken into decisions: the model picks one step at a time, selects among candidate solutions, or makes one meta decision about the instance, and the harness scores the result against an exact MILP optimum and greedy or beam baselines. The paper sweep (17 models, 97 configurations each) is published as a release with every response cached. Mock models allow an offline smoke run.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/NicolasFloresF/jev4net) |
| Maintainer | Nicolas Flores and the jev4net authors ([NicolasFloresF](https://github.com/NicolasFloresF)). Independently curated. |
| Format | Python package and CLI (uv) |
| Requirements | Python with uv; an OpenRouter API key for live model calls (mock models need none). |
| License | [MIT](https://github.com/NicolasFloresF/jev4net/blob/463de9c83e2beb6276696aee8a3813a1d4272225/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev4net/client.py`](https://github.com/NicolasFloresF/jev4net/blob/463de9c83e2beb6276696aee8a3813a1d4272225/jev4net/client.py) at the pinned commit. |

## When to use

- Researchers asking how far typed decisions get on combinatorial network problems.
- Mismatch: a production optimizer; exact solvers remain the reference.

## How it works

`jev4net/client.py` sends each typed decision to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`), with `typesafe/jev-1.14` among the configured models, and caches responses by request hash. Integration evidence: [`jev4net/client.py`](https://github.com/NicolasFloresF/jev4net/blob/463de9c83e2beb6276696aee8a3813a1d4272225/jev4net/client.py).

## Get started

Install, fetch the datasets, run the offline smoke sweep, then a live task.

```sh
git clone https://github.com/NicolasFloresF/jev4net && cd jev4net
uv sync && bash scripts/fetch_data.sh all
python -m jev4net sweep configs/smoke.yaml   # mock models, no key
python -m jev4net run --task te_paths --model typesafe/jev-1.14 --n 5
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paper sweep release files: [github.com/NicolasFloresF/jev4net/releases](https://github.com/NicolasFloresF/jev4net/releases)

## Limits and data handling

Problem states go to OpenRouter and the model providers. The README notes that decision models handle quantities poorly, which is why problems are decomposed.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 463de9c83e2b](https://github.com/NicolasFloresF/jev4net/tree/463de9c83e2beb6276696aee8a3813a1d4272225). Inspected the README, LICENSE and `jev4net/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
