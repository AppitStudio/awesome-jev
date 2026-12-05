# System-1 RAG by Abdul Khader (a RAG pipeline where Jev gates retrieved chunks in one parallel wave before an LLM answers)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A Python RAG pipeline: hybrid BM25 + dense retrieval (or Qdrant/Chroma) with ACL pre-filtering, then Jev judges the top candidates in parallel, drops irrelevant or unsafe chunks and short-circuits before the LLM when nothing clears the bar; a System 2 LLM (OpenAI, Gemini, Anthropic or OpenAI-compatible) writes a cited answer from the verified chunks. The README reports on 100 RGB questions 95.7% answerable accuracy (vs 97.1% for a cross-encoder) and 73.3% rejection of unanswerable ones (vs 40.0%).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/davyjones7321/system1-rag) |
| Maintainer | [Abdul Khader (davyjones7321)](https://github.com/davyjones7321). Independently curated. |
| Format | Python package + FastAPI server + Gradio app |
| Requirements | Python with pip; `TYPESAFE_API_KEY` and one LLM provider key; optional Qdrant or Chroma. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`rag/jev_client.py`](https://github.com/davyjones7321/system1-rag/blob/0e1ce30d75d2068e9d6434297b877fd9829100f4/rag/jev_client.py) at the pinned commit. |

## When to use

- Teams who want a cheaper, calibrated relevance gate in place of a cross-encoder reranker, and fewer LLM calls on unanswerable questions.
- Mismatch: questions that need many weak chunks combined; the gate drops chunks that are not individually relevant.

## How it works

`rag/jev_client.py` posts each candidate chunk with the question to `https://api.typesafe.ai/v1/systemone` (default `jev-1.13.0`) and keeps chunks above the confidence threshold; `rag/` then builds the cited prompt for the chosen LLM. Integration evidence: [`rag/jev_client.py`](https://github.com/davyjones7321/system1-rag/blob/0e1ce30d75d2068e9d6434297b877fd9829100f4/rag/jev_client.py).

## Get started

Install, add the two keys, point it at a local folder and start the API.

```sh
git clone https://github.com/davyjones7321/system1-rag && cd system1-rag
pip install -e ".[docs]"
cp .env.example .env   # TYPESAFE_API_KEY + LLM provider key
uvicorn rag.api:app --port 8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Guide: [github.com/davyjones7321/system1-rag/blob/0e1ce30d75d2068e9d6434297b877fd9829100f4/GUIDE.md](https://github.com/davyjones7321/system1-rag/blob/0e1ce30d75d2068e9d6434297b877fd9829100f4/GUIDE.md)

## Limits and data handling

Questions and candidate chunks go to TypeSafe, and the kept chunks to your LLM provider. Benchmarks are the maintainer's runs. First published 2026-12-05. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 0e1ce30d75d2](https://github.com/davyjones7321/system1-rag/tree/0e1ce30d75d2068e9d6434297b877fd9829100f4). Inspected the README, licence status (no licence file) and `rag/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
