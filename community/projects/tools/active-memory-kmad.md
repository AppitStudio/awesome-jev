# active_memory by Kevin Madura (a research context shaper for long-running coding agents that uses Jev to score each step so old history can be folded away)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python research project on keeping a long-running agent's prompt small. The full trace goes into an SQLite store with full-text search the agent can query; the prompt keeps a folded summary, pinned discoveries and a decaying recent tail. Jev scores each step with three yes/no questions (does it advance the goal, is it a dead end, does it invalidate an earlier step), which decides what stays pinned. The README reports paired results on Terminal-Bench 2.0, a live database and log task and Who&When, for example about 59% fewer input tokens and half the cost against a raw-log baseline at a lower pass rate (10/21 against 13/21).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kmad/active-memory) |
| Maintainer | [Kevin Madura (kmad)](https://github.com/kmad). Independently curated. |
| Format | Python research code (DSPy) with evaluation scripts and committed results |
| Requirements | Python 3.12 and uv; a TypeSafe API key for Jev scoring plus keys for the agent models used in the evaluations. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/active_memory/scorer.py`](https://github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/src/active_memory/scorer.py) at the pinned commit. |

## When to use

- Researchers and agent builders comparing ways to compress long agent traces.
- Mismatch: a drop-in memory library; this is experiment code with a report, not a packaged product.

## How it works

`src/active_memory/scorer.py` defines a DSPy signature with three `Noul` outputs and runs it on `jev-latest` through `dspy[typesafe]`, caching scores in SQLite by content hash; `shaper.py` uses the scores to pin or fold steps. Integration evidence: [`src/active_memory/scorer.py`](https://github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/src/active_memory/scorer.py).

## Get started

Sync the environment, run the tests and re-check the committed results; live evaluations need your own model keys.

```sh
git clone https://github.com/kmad/active-memory.git && cd active-memory
uv sync --python 3.12
.venv/bin/pytest tests/ -q
.venv/bin/python scripts/analyze_results.py   # re-checks committed results
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Full report: [github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/REPORT.md](https://github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/REPORT.md)
- Context shaper: [github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/src/active_memory/shaper.py](https://github.com/kmad/active-memory/blob/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2/src/active_memory/shaper.py)

## Limits and data handling

Trace steps go to TypeSafe for scoring, and to the other model providers used in the experiments. Results are the maintainer's own, on small paired samples. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 22b690cd9f32](https://github.com/kmad/active-memory/tree/22b690cd9f32ccb9b81e684e7c8e8ce3887657b2). Inspected the README, the repository root (no licence file) and `src/active_memory/scorer.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
