# Jev4Tabular

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Evaluation harness that runs TypeSafe Jev and language models on TabArena classification, multiclass and regression datasets.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/TenofHearts/Jev4Tabular) |
| Maintainer | [TenofHearts](https://github.com/TenofHearts). Independently curated. |
| Format | Benchmark and Python library |
| Requirements | Python 3.12 and uv; TabArena extra for benchmark datasets; TYPESAFE_API_KEY for live runs. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/jev_tabular/backends/jev/api.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/backends/jev/api.py), [src/jev_tabular/config.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/config.py) at the pinned commit. |

## When to use

- You want to evaluate Jev on standard tabular datasets with repeatable splits.
- You want an example of batching, caching and pinning model versions for a large evaluation.

## How it works

Zero-shot fitting records the schema and target labels. Each row becomes a Choice question for classification or a Score question for regression, with up to 50 rows batched per request. The runner resolves a model alias to a concrete version before starting, caches responses and splits batches that exceed the context limit. Integration evidence: [src/jev_tabular/backends/jev/api.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/backends/jev/api.py), [src/jev_tabular/config.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/config.py) at the pinned commit.

## Get started

Install and list the planned work without inference:

```sh
uv sync --locked --extra tabarena --group dev
uv run jev-tabular run --config configs/smoke.yaml --dry-run
```

For a live run, export TYPESAFE_API_KEY and run uv run jev-tabular run --config configs/smoke.yaml. Even the smoke configuration evaluates a whole test partition, and a full run makes many paid requests.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/README.md)
- configs/full.yaml: [configs/full.yaml](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/configs/full.yaml)
- Jev integration: [src/jev_tabular/backends/jev/api.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/backends/jev/api.py)
- Jev integration: [src/jev_tabular/config.py](https://github.com/TenofHearts/Jev4Tabular/blob/ad620393f36432d8140aa0d29bd215119e9b9a67/src/jev_tabular/config.py)

## Limits and data handling

No license file was present at the reviewed commit. This is an independently published harness; no benchmark results were reproduced for this listing. Table features are sent to TypeSafe. Default concurrency is 24 requests with no explicit rate limiter. Opaque numeric labels need descriptions before results are meaningful.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit ad620393f364](https://github.com/TenofHearts/Jev4Tabular/tree/ad620393f36432d8140aa0d29bd215119e9b9a67). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
