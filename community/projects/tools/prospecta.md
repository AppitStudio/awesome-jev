# Prospecta by Donald Thompson (long-term agent memory on Postgres, where Jev decides whether a chat message needs a recall at all)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A Python library, CLI and HTTP service that stores agent or personal notes verbatim as chunks in Postgres (pgvector) and hands back cited evidence: one native query fuses semantic, stemmed and exact-phrase retrieval, then a cross-encoder reranks. Jev (`typesafe/jev-1.14` via OpenRouter's System One endpoint) is the default decision model for the Stage 0 gate, which skips acknowledgements and live-state questions before a chat message costs a recall, and for an optional Stage 3 sufficiency check (off by default) that lets `ask` widen its search once. Without an OpenRouter key retrieval still works, ungated; `PROSPECTA_JEV=off` opts out.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/witt3rd/prospecta) |
| Maintainer | [Donald Thompson (witt3rd)](https://github.com/witt3rd). Independently curated. |
| Format | Python library, CLI and HTTP service on Postgres + pgvector (v1.0+) |
| Requirements | Python, Postgres with pgvector 0.8+ (Docker compose provided), an embedder (OpenAI via LiteLLM or local sentence-transformers); an `OPENROUTER_API_KEY` for the reranker, the Jev gate and `ask` answers. |
| License | [MIT](https://github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`prospecta/stages.py`](https://github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/prospecta/stages.py) at the pinned commit. |

## When to use

- Giving an agent durable, citable memory where Jev cheaply decides which chat turns are worth a recall.
- Mismatch: a hosted memory service, or a setup that can't send queries to OpenRouter (retrieval still works, but without the Jev gate or rerank).

## How it works

`prospecta/stages.py` sets the decision model (`PROSPECTA_DECISION_MODEL`, default `typesafe/jev-1.14`) and posts typed questions to `https://openrouter.ai/api/v1/systemone`; `prospecta/cli/_common.py` builds the Jev scorer when an OpenRouter key is present. Integration evidence: [`prospecta/stages.py`](https://github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/prospecta/stages.py).

## Get started

Install from a checkout (no PyPI release was found on the review date), start the bundled Postgres, then retain and search a note.

```sh
git clone https://github.com/witt3rd/prospecta.git && cd prospecta
pip install -e '.[defaults]'
export OPENAI_API_KEY=... OPENROUTER_API_KEY=... POSTGRES_PASSWORD=changeme
export DATABASE_URL=postgresql://prospecta:changeme@localhost:5432/prospecta
prospecta init
prospecta retain "Kelly was born March 4th 1990" --source kelly.md
prospecta search "Kelly birthday"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (modes, stages, quickstart): [github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/README.md](https://github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/README.md)
- Design document: [github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/docs/postgres-hybrid.md](https://github.com/witt3rd/prospecta/blob/52b21929f29150d79abe5dd420dbd116353ed619/docs/postgres-hybrid.md)
- Tests: [github.com/witt3rd/prospecta/tree/52b21929f29150d79abe5dd420dbd116353ed619/tests](https://github.com/witt3rd/prospecta/tree/52b21929f29150d79abe5dd420dbd116353ed619/tests)

## Limits and data handling

Queries (and, for `ask`, retrieved snippets) go to OpenRouter and the routed providers; notes are stored in your own Postgres. The README says `pip install prospecta`, but no PyPI package was found on the review date, so install from source. Benchmark and latency figures are the maintainer's.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 52b21929f291](https://github.com/witt3rd/prospecta/tree/52b21929f29150d79abe5dd420dbd116353ed619). Inspected the README, LICENSE and `prospecta/stages.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
