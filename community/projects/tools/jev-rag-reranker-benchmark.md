# Jev as a RAG reranker and chunk filter by Devanshu Pathak (BEIR benchmark of Jev vs Cohere Rerank, Laya, Claude Haiku and Nova Lite, plus a small reranking library)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Benchmark and library for using Jev's yes/no probabilities on retrieved chunks. Every reranker gets the same BM25 top-20 candidates on BEIR (SciFact by default): Jev asks one Noul per query-chunk pair, compared with Cohere Rerank (direct and on Bedrock), the local Laya model and cheap LLMs (Claude Haiku 5.5, Amazon Nova Lite). It measures ranking quality (nDCG@10, MRR@10, recall), whether a probability threshold can send fewer chunks than a fixed top-k with the same recall, calibration, latency and cost. The `jev_rerank` package can be used on its own and depends only on `typesafe-sdk`. Results are the author's own runs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/devanshupathak9/jev-reranker) |
| Maintainer | [Devanshu Pathak](https://github.com/devanshupathak9). Independently curated. |
| Format | Python package and benchmark scripts with a Jupyter analysis notebook |
| Requirements | Python with `typesafe-sdk` 0.7.2 and a TypeSafe API key; Cohere and AWS Bedrock credentials for the other rerankers; torch for local Laya (optional). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_rerank/reranker.py`](https://github.com/devanshupathak9/jev-reranker/blob/addce5fb5ea891bfb21997663f4bc0f0cf00297c/jev_rerank/reranker.py) at the pinned commit. |

## When to use

- RAG builders deciding whether a decision model can replace a reranker or a fixed top-k.
- Mismatch: a hosted reranking API.

## How it works

`jev_rerank/reranker.py` sends each candidate chunk as a Noul question to Jev through `typesafe-sdk` and ranks or filters by P(yes); `scripts/run.py` drives the benchmark. Integration evidence: [`jev_rerank/reranker.py`](https://github.com/devanshupathak9/jev-reranker/blob/addce5fb5ea891bfb21997663f4bc0f0cf00297c/jev_rerank/reranker.py).

## Get started

Run the setup script (creates a venv, installs and runs the offline tests), then add your keys to `.env`.

```sh
git clone https://github.com/devanshupathak9/jev-reranker && cd jev-reranker
source setup.sh
python scripts/run.py --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Analysis notebook: [github.com/devanshupathak9/jev-reranker/blob/main/analysis.ipynb](https://github.com/devanshupathak9/jev-reranker/blob/main/analysis.ipynb)

## Limits and data handling

Benchmark queries and chunks are sent to TypeSafe and to the other providers you enable. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit addce5fb5ea8](https://github.com/devanshupathak9/jev-reranker/tree/addce5fb5ea891bfb21997663f4bc0f0cf00297c). Inspected the README, licence status (no licence file) and `jev_rerank/reranker.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
