# DocPilot by Adarsh Shukla (cited Q&A over SEC 10-K filings, where Jev routes each question to fast RAG or the agent)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Agentic RAG project over SEC 10-K filings with chunk-level citations, hybrid BM25 + FAISS retrieval with reranking, a LangGraph corrective-RAG agent, an AST-safe calculator and a refusal when evidence is missing. In `auto` mode Jev decides per question whether a single-shot cited RAG answer is enough or the slower agent is needed, returning a label with its confidence; if the key is missing or the call fails it falls back to the agent so answering never blocks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/adarshshukla4312/docpilot) |
| Maintainer | [Adarsh Shukla (adarshshukla4312)](https://github.com/adarshshukla4312). Independently curated. |
| Format | Python app (FastAPI + CLI, Docker Compose) |
| Requirements | Python 3.11+; an OpenRouter API key (generation and the Jev router); an SEC EDGAR user-agent string. |
| License | [MIT](https://github.com/adarshshukla4312/docpilot/blob/d159d976aeee6551c571e9e1783ded9c1babc1b8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`docpilot/router.py`](https://github.com/adarshshukla4312/docpilot/blob/d159d976aeee6551c571e9e1783ded9c1babc1b8/docpilot/router.py) at the pinned commit. |

## When to use

- Developers building financial Q&A who want a cheap router in front of an expensive agent loop.
- Mismatch: investment advice; answers are only as good as the indexed filings.

## How it works

`docpilot/router.py` calls OpenRouter's Decisions endpoint with `~typesafe/jev-latest` and a `choice` between `rag` and `agent`, recording confidence, cost and latency for each routed query. Integration evidence: [`docpilot/router.py`](https://github.com/adarshshukla4312/docpilot/blob/d159d976aeee6551c571e9e1783ded9c1babc1b8/docpilot/router.py).

## Get started

Install, download and index a few filings, then ask questions in auto mode.

```sh
git clone https://github.com/adarshshukla4312/docpilot && cd docpilot
pip install -r requirements.txt
cp .env.example .env              # OPENROUTER_API_KEY, SEC_USER_AGENT
python scripts/download_filings.py --years 1
python scripts/build_index.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture and quick start: [github.com/adarshshukla4312/docpilot#readme](https://github.com/adarshshukla4312/docpilot#readme)

## Limits and data handling

Questions go to OpenRouter (Jev for routing, the generation model for answers). Filings are downloaded from SEC EDGAR.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit d159d976aeee](https://github.com/adarshshukla4312/docpilot/tree/d159d976aeee6551c571e9e1783ded9c1babc1b8). Inspected the README, LICENSE and `docpilot/router.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
