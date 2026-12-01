# DecisionRAG on Japanese privacy law by Ippei Goto (retriever-free retrieval where Jev walks the document tree and Claude writes the answer, with evals against vector, BM25, rerank and long-context baselines)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Runnable reproduction of the DecisionRAG paper (retriever-free retrieval with decision models) on 8 Japanese statutes plus the Personal Information Protection Commission's guidelines and Q&A (2,408 passages). Jev judges groups, articles and passages level by level with Noul questions, re-orders the top 10 with a Choice and checks whether an answer exists; Claude answers from the top 5 with citations. On 81 held-out questions the README reports Hit@1 of 0.96 and 0.95, on par with Claude reranking and long context and far above vector and BM25 search, at about 0.8 s and $0.0045 per query. Japanese README with an English summary; not legal advice. Distinct from the listed DecisionRAG implementation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nibura2002/decision-rag) |
| Maintainer | Ippei Goto ([nibura2002](https://github.com/nibura2002)). Independently curated. |
| Format | Python package and CLI (uv) |
| Requirements | Python with uv; paid TypeSafe and Anthropic API keys (OpenAI only for the vector baselines). |
| License | [MIT](https://github.com/nibura2002/decision-rag/blob/839e17d5054b8ef6ecba55755d2226bbcc2cbf43/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/decision_rag/jev/client.py`](https://github.com/nibura2002/decision-rag/blob/839e17d5054b8ef6ecba55755d2226bbcc2cbf43/src/decision_rag/jev/client.py) at the pinned commit. |

## When to use

- Developers testing tree navigation by a decision model as an alternative to a retriever on structured documents.
- Mismatch: legal advice, or corpora with no usable structure.

## How it works

`src/decision_rag/jev/client.py` wraps the official `typesafe-sdk` (`jev-1.14.0`) with a request cache and replay mode, and `navigation/navigator.py` asks the per-level questions. Integration evidence: [`src/decision_rag/jev/client.py`](https://github.com/nibura2002/decision-rag/blob/839e17d5054b8ef6ecba55755d2226bbcc2cbf43/src/decision_rag/jev/client.py).

## Get started

Install, fetch the official texts locally, build the tree, then query or run the evals.

```sh
git clone https://github.com/nibura2002/decision-rag && cd decision-rag
uv sync
uv run decision-rag ingest   # fetches statutes and PPC documents
uv run decision-rag --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results tables (README, Japanese): [github.com/nibura2002/decision-rag#readme](https://github.com/nibura2002/decision-rag#readme)

## Limits and data handling

Questions and passage descriptions go to TypeSafe and the top passages to Anthropic. Evaluation questions were written with Claude. Legal texts are fetched locally and not redistributed; PPC content is under PDL1.0.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 839e17d5054b](https://github.com/nibura2002/decision-rag/tree/839e17d5054b8ef6ecba55755d2226bbcc2cbf43). Inspected the README, LICENSE and `src/decision_rag/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
