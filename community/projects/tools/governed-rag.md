# Governed RAG

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Developer-first cited RAG platform for regulated domains using TypeSafe Jev (or a self-hosted adapter) for System 1 decision routing alongside LangGraph corrective retrieval and deterministic citation checks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/arijit-ix/governed_rag) |
| Maintainer | [arijit-ix](https://github.com/arijit-ix). Independently curated. |
| Format | Python RAG platform & LangGraph pipeline (MIT) |
| Requirements | Python, PostgreSQL (`DATABASE_URL`), a TypeSafe API key (or self-hosted decision model), and an LLM provider key (LiteLLM / NVIDIA NIM) configured in `.env`. |
| License | [MIT](https://github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/adapters/decision/jev.py`](https://github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/src/adapters/decision/jev.py) at the pinned commit. |

## When to use

- You want a reference RAG architecture for regulated domains that separates fast System 1 routing/gating (Jev) from System 2 synthesis and deterministic citation verification.
- You want pluggable decision adapters that can switch between TypeSafe Jev and a self-hosted decision endpoint.

## How it works

Ingestion parses, chunks, and scans documents before indexing in PostgreSQL; at query time, a LangGraph pipeline calls the System 1 decision adapter (`src/adapters/decision/jev.py` targeting `/v1/systemone` for typed `choice`/`score`/`noul` judgments) to route retrieval and gate responses before deterministic citation checks. Integration evidence: [`src/adapters/decision/jev.py`](https://github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/src/adapters/decision/jev.py).

## Get started

```sh
git clone https://github.com/arijit-ix/governed_rag.git
cd governed_rag
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/src/adapters/decision/jev.py](https://github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/src/adapters/decision/jev.py)
- Project README: [github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/README.md](https://github.com/arijit-ix/governed_rag/blob/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4/README.md)

## Limits and data handling

Requires PostgreSQL and external model API keys for live runs; documents and queries are sent to configured inference providers and may incur charges. The full stack was not executed on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 5e825bc1d349](https://github.com/arijit-ix/governed_rag/tree/5e825bc1d349f9e3aba2663a95a8df4a9c4e29a4). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
