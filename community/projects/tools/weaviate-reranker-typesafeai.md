# Weaviate reranker-typesafeai (rerank Weaviate search results with Jev: write a yes/no condition and get the probability it holds for each object)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

An official Weaviate module, added in v1.41, that uses Jev as a reranker. Instead of a relevance query you write a condition such as "The customer is about to churn"; Weaviate runs the search, asks Jev a Noul question about each returned object, and returns the probability as `rerank_score`. Works on text properties and on image blobs (PNG or JPEG), so it can judge visual conditions. Only the objects the search returns are judged, which keeps cost bounded. Weaviate's launch post reports a NevIR negation benchmark where Jev reached 80% versus 71% for Voyage rerank-3, 65% for OpenAI gpt-6-luna and 62% for Cohere Rerank 5 Pro, while noting Voyage stayed ahead on plain-relevance FIQA (0.559 vs 0.523 nDCG@10).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/weaviate/weaviate/tree/v1.41.3/modules/reranker-typesafeai) |
| Maintainer | [Weaviate](https://github.com/weaviate) (module by Jose Luis Franco). Independently curated. |
| Format | Weaviate server module (Go) + client configuration (`Configure.Reranker.typesafeai()`) |
| Requirements | Weaviate 1.41+ with the module enabled (on by default with other API modules) and a TypeSafe key via `TYPESAFEAI_APIKEY` or the `X-Typesafeai-Api-Key` header. Default model `jev-latest`. |
| License | [BSD-3-Clause (module code outside the enterprise `wl` directory)](https://github.com/weaviate/weaviate/blob/1f4003d784f4902ad66c5a800a6ce8d7064ddaae/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/CShorten30/status/2131046369406095806)). |
| Jev evidence | [`modules/reranker-typesafeai/clients/ranker.go`](https://github.com/weaviate/weaviate/blob/1f4003d784f4902ad66c5a800a6ce8d7064ddaae/modules/reranker-typesafeai/clients/ranker.go) at the pinned release. |

## When to use

- Ranking search hits by a condition the text never states outright (churn risk, a visual property, a policy breach).
- Mismatch: pure "most relevant first" ranking, where the launch post shows a classic reranker can still be ahead; wrap the query as a relevance statement if you use Jev for that.

## How it works

`modules/reranker-typesafeai/clients/ranker.go` posts up to 50 documents per request to `/v1/systemone` (default host `https://api.typesafe.ai`), one Noul question per document with the rerank query as the instruction, and halves batches on `max_tokens_exceeded`. A 429 or 5xx fails the whole query rather than returning a partial page. Integration evidence: [`modules/reranker-typesafeai/clients/ranker.go`](https://github.com/weaviate/weaviate/blob/1f4003d784f4902ad66c5a800a6ce8d7064ddaae/modules/reranker-typesafeai/clients/ranker.go).

## Get started

Create a collection with the TypeSafe AI reranker, then pass a condition as the rerank query.

```sh
# Python client, Weaviate 1.41+
# headers={'X-Typesafeai-Api-Key': '...'}
client.collections.create('Tickets', reranker_config=Configure.Reranker.typesafeai())
tickets.query.hybrid('refund not received', limit=10,
    rerank=Rerank(prop='text', query='The customer is about to churn'))
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Launch post: [weaviate.io/blog/decision-models-as-rerankers-in-weaviate](https://weaviate.io/blog/decision-models-as-rerankers-in-weaviate)
- Module PR: [github.com/weaviate/weaviate/pull/13744](https://github.com/weaviate/weaviate/pull/13744)
- Release notes: [github.com/weaviate/weaviate/releases/tag/v1.41.0](https://github.com/weaviate/weaviate/releases/tag/v1.41.0)

## Limits and data handling

Retrieved object text or images are sent to TypeSafe on every reranked query. Benchmark figures are Weaviate's own and summarised in the launch post; a fuller write-up was promised separately. The module's request header can point to another System One host only when a header key is also supplied.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [Weaviate v1.41.3](https://github.com/weaviate/weaviate/tree/1f4003d784f4902ad66c5a800a6ce8d7064ddaae/modules/reranker-typesafeai). Inspected the module source (`config.go`, `clients/ranker.go`), the repository LICENSE (BSD-3-Clause outside `wl/`), the v1.41.0 release notes and Weaviate's launch post at v1.41.3; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
