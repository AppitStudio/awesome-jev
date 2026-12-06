# DIRT Index by Jeffrey Arnold (decision models ranked by one latent skill from Jev Decision Index Brier scores, anchored at Jev 1.14)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

An item-response-theory ranking of decision models: it fits one latent skill per model from Brier scores on the Jev Decision Index 0.3 public suite (39 benchmarks, 184 models) and reports it on a scale where 0 is a uniform guess and 50 is Jev 1.14, with 90% posterior and benchmark-resampling intervals for scores and ranks. The full pipeline (suite rebuild, scoring, model fit, page build) is a DVC project, and the results page is published. Alpha 0.1; method and ranks may change.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jrnold/dirt-index) |
| Maintainer | [Jeffrey Arnold](https://github.com/jrnold). Independently curated. |
| Format | Python (uv) + DVC pipeline with a static results page |
| Requirements | Python with uv; rebuilding the suite takes about an hour; TypeSafe and OpenRouter keys only to re-run model scoring (paid). |
| License | [MIT](https://github.com/jrnold/dirt-index/blob/06ce889edad8f51914070c2f6ba85c03749eedd8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/run_local_models.py`](https://github.com/jrnold/dirt-index/blob/06ce889edad8f51914070c2f6ba85c03749eedd8/scripts/run_local_models.py) at the pinned commit. |

## When to use

- Anyone comparing decision models who wants uncertainty intervals on ranks rather than a single leaderboard number.
- Mismatch: choosing a model for one specific task; the index summarises a public benchmark suite.

## How it works

`scripts/run_local_models.py` scores models against the rebuilt suite, including Jev (`jev-1.14.0` at `https://api.typesafe.ai`); `src/skill_index/anchor.py` sets the index scale (0 at a uniform guess, 50 at the anchor model, which the README names as Jev 1.14). Integration evidence: [`scripts/run_local_models.py`](https://github.com/jrnold/dirt-index/blob/06ce889edad8f51914070c2f6ba85c03749eedd8/scripts/run_local_models.py).

## Get started

Browse the published page, or rebuild the pipeline locally.

```sh
git clone https://github.com/jrnold/dirt-index.git && cd dirt-index
uv sync
bash scripts/rebuild_suite.sh ~/data/decision-index
uv run dvc repro
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results page: [jrnold.github.io/dirt-index/](https://jrnold.github.io/dirt-index/)
- Jev Decision Index (data source): [github.com/apolinario/decision-index](https://github.com/apolinario/decision-index)

## Limits and data handling

Alpha: method, scores and ranks may change. Built on the public suite only (not the Decision Index's private tests); rebuilt suite data is not redistributed.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 06ce889edad8](https://github.com/jrnold/dirt-index/tree/06ce889edad8f51914070c2f6ba85c03749eedd8). Inspected the README, LICENSE and `scripts/run_local_models.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
