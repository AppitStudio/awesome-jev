# jev-hybrid-search-benchmark

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Paired FiQA hybrid-search reranking benchmark comparing `jev-1.16.0` (30 parallel Noul questions) against an INT8 ONNX MiniLM cross-encoder across 648 queries.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark) |
| Maintainer | [kotikkonstantin](https://github.com/kotikkonstantin). Independently curated. |
| Format | Python retrieval benchmark and static HTML report (MIT) |
| Requirements | Python 3.10+, `typesafe_sdk`, and `TYPESAFE_API_KEY` to reproduce live `jev-1.16.0` runs (saved JSONL results included). |
| License | [MIT](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/jev.py) at the pinned commit. |

## When to use

- You want an open, paired reranking evaluation comparing `jev-1.16.0` against a local `ms-marco-MiniLM-L6-v2` cross-encoder on the same 30 candidate passages per query.
- You want reusable code showing `AsyncTypeSafeClient` batching 30 independent Noul questions per query with saved query-level scores.

## How it works

Builds a 30-passage hybrid retrieval pool (BM25 + embeddings) per FiQA query, scores every passage with `cross-encoder/ms-marco-MiniLM-L6-v2` (INT8 ONNX on CPU) and with `jev-1.16.0` via `AsyncTypeSafeClient` (`jev.py`), and freezes dev thresholds before evaluating 648 test queries (19,440 pairs). Integration evidence: [`jev.py`](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/jev.py).

## Get started

Clone the repository and inspect the saved results (`report.html`, `results/summary.json`) or follow `REPRODUCE.md` to re-run stages.

```sh
git clone https://github.com/kotikkonstantin/jev-hybrid-search-benchmark.git
cd jev-hybrid-search-benchmark
python3 bench.py verify
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev 1.16 async Noul reranker script: [github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/jev.py](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/jev.py)
- Benchmark driver and stage freeze: [github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/bench.py](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/blob/2605faf0fcd9554887b469840cfe5dafca86f2fc/bench.py)

## Limits and data handling

Re-running live Jev scoring across all 648 test queries calls TypeSafe and incurs API costs. Published metrics are author-reported on FiQA and were not re-executed on the review host.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 2605faf0fcd9](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/tree/2605faf0fcd9554887b469840cfe5dafca86f2fc). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
