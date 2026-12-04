# Investigation Certificates by Harshdip Saha (TigerGraph GraphRAG that proves it saw every matching record, with Jev routing questions)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A TigerGraph hackathon GraphRAG pipeline that ships each answer with an Investigation Certificate: the graph's own COUNT of matching records next to the evidence the agent actually inspected, so counting and superlative questions can be shown complete or flagged as incomplete. A router sorts each question into a completeness class; five templates handle known shapes and Jev classifies the rest.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag) |
| Maintainer | [Harshdip Saha](https://github.com/HarshdipSaha). Independently curated. |
| Format | Python package + TigerGraph GSQL queries + dashboard |
| Requirements | Python 3.12+; a TigerGraph Savanna workspace and a Groq key for live runs; a TypeSafe key optional for the Jev router. |
| License | [MIT](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`agrag/decision.py`](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/agrag/decision.py) at the pinned commit. |

## When to use

- RAG builders who need provable completeness on counting and aggregation questions and want a cheap question router.
- Mismatch: general chat over documents; the templates are benchmark-scoped.

## How it works

`agrag/decision.py` wraps Jev (`POST https://api.typesafe.ai/v1/systemone`, `jev-latest` by default) behind a decision-model interface and uses typed questions to classify non-templated questions into completeness classes; `scripts/benchmark_jev.py` compares the router with and without Jev. Integration evidence: [`agrag/decision.py`](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/agrag/decision.py).

## Get started

Install and run the offline test suite; live runs need a TigerGraph workspace and keys in `.env`.

```sh
git clone https://github.com/HarshdipSaha/tigergraph-agentic-graphrag && cd tigergraph-agentic-graphrag
pip install -r requirements.txt && pip install -e .
python -m pytest --ignore=tests/integration   # offline, in-memory backend
cp .env.example .env   # TG_HOST/TG_GRAPH/TG_SECRET, GROQ_API_KEY, optional JEV_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark summary: [github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/results/summary.json](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/results/summary.json)
- Jev notes: [github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/JEV.md](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/blob/13bbc23da4cb53538a4c639949383e7a94e2759d/JEV.md)

## Limits and data handling

Questions go to TypeSafe when the Jev router is on and to Groq for tie-breaks. The 99% vs 43% accuracy badge is the author's own benchmark.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 13bbc23da4cb](https://github.com/HarshdipSaha/tigergraph-agentic-graphrag/tree/13bbc23da4cb53538a4c639949383e7a94e2759d). Inspected the README, LICENSE and `agrag/decision.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
