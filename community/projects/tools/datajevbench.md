# DataJevBench by the DataJuicer Team (a 500-task English and Chinese benchmark of decisions in data workflows, with hosted Jev 1.14 among 15 evaluated decision models)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark for decisions inside data workflows: which records to keep, which processing steps to choose, how to judge output quality, whether evidence supports an analysis and what to do next. v0.5 has 500 tasks across six subsets in English and Chinese, with all tasks and reference answers published. The leaderboard (snapshot 2026-12-09) scores 15 decision models on accuracy, ECE and Brier; hosted Jev 1.14 is 10th at 73.8% with 476 of 500 valid answers, so its calibration metrics are blank. Models are run through a `/v1/systemone` HTTP engine or a Python adapter.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/datajuicer/DataJevBench) |
| Maintainer | [DataJuicer Team](https://github.com/datajuicer). Independently curated. |
| Format | Benchmark data + Python harness (CLI) |
| Requirements | Python 3.10+ for verification, HTTP evaluation and scoring; a `/v1/systemone` endpoint (such as TypeSafe's, with your key) or a Python model adapter to run new evaluations. |
| License | [MIT (benchmark data only; code and docs have no licence yet)](https://github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`results/leaderboard.json`](https://github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/results/leaderboard.json) at the pinned commit. |

## When to use

- Comparing Jev with other decision models on data-curation and pipeline decisions before picking one.
- Mismatch: general-purpose classification accuracy; tasks are specific to data workflows.

## How it works

`datajevbench/engines.py` includes a `SystemOneHTTP` engine that sends each task's state and questions to a `/v1/systemone` endpoint; the Jev 1.14 entry in `results/leaderboard.json` (`typesafe/jev-1.14`, hosted decision API, evaluated 2026-10-28) records settings and evidence hashes. Integration evidence: [`results/leaderboard.json`](https://github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/results/leaderboard.json).

## Get started

Install the package, verify the published data, and run the configuration check before pointing it at a model.

```sh
git clone https://github.com/datajuicer/DataJevBench
cd DataJevBench && python -m pip install -e .
python -m datajevbench verify
python -m datajevbench doctor --engine datajevbench.engines:create_http \
  --engine-options configs/systemone.example.json --model-id your-model
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Task design: [github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/docs/design.md](https://github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/docs/design.md)
- Data: [github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/benchmark/README.md](https://github.com/datajuicer/DataJevBench/blob/8c17ca1c4af580bd556d437b8ec22c68e578e24f/benchmark/README.md)
- Data-Juicer: [github.com/datajuicer/data-juicer](https://github.com/datajuicer/data-juicer)

## Limits and data handling

Results are the maintainers' own and weren't reproduced on the review host; historical per-task predictions aren't bundled. Only the benchmark data is MIT; the repository's code, docs and illustrations have no licence yet, so treat them as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 8c17ca1c4af5](https://github.com/datajuicer/DataJevBench/tree/8c17ca1c4af580bd556d437b8ec22c68e578e24f). Inspected the README, LICENSE, `datajevbench/engines.py` and `results/leaderboard.json` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
