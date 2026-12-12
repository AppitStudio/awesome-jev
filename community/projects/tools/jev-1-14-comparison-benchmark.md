# System 1 Decision Benchmark (etsabary; formerly Jev 1.14 comparison benchmark)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Versioned benchmark of single-answer decisions across hosted decision models (Jev 1.14 and 1.13 among them), local models and reasoning-disabled LLM references, with accuracy, latency, cost and category results; the current provisional v5 uses 1,456 questions across 43 categories, and the original v4 bank and reports are kept.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/etsabary/system-1-decision-benchmark) |
| Maintainer | [etsabary](https://github.com/etsabary). Independently curated. |
| Format | Python benchmark scripts, data, figures and reports (HTML reports on GitHub Pages) |
| Requirements | Python 3; provider keys (for example OpenRouter) only to rerun model calls. |
| License | [MIT](https://github.com/etsabary/system-1-decision-benchmark/blob/d2d1dd5b814a8663db2a683296ff227f76433351/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/run_benchmark.py`](https://github.com/etsabary/system-1-decision-benchmark/blob/d2d1dd5b814a8663db2a683296ff227f76433351/scripts/run_benchmark.py) at the pinned commit. |

## When to use

- Compare Jev with other hosted decision models and local models on the same single-answer questions before choosing or upgrading.
- Reuse the question bank, recorded responses and analysis scripts for your own model comparison.
- Mismatch: the author's own question bank and collection dates; results are the maintainer's measurements, not reproduced here, and v5 is marked provisional.

## How it works

Every configuration gets the same instructions, facts, question and options in the same order; the scripts collect first attempts (through OpenRouter or native provider endpoints), keep every recorded response, separate wrong valid answers from errors, and report accuracy, median/p95 latency and cost. v5 removes the 701 questions every configuration in the v4 main graph answered correctly and keeps the rest. Integration evidence: [`scripts/run_benchmark.py`](https://github.com/etsabary/system-1-decision-benchmark/blob/d2d1dd5b814a8663db2a683296ff227f76433351/scripts/run_benchmark.py).

## Get started

From the upstream README (not run on the review host):

```sh
git clone https://github.com/etsabary/system-1-decision-benchmark.git && cd system-1-decision-benchmark
python3 scripts/validate.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Current report: [etsabary.github.io/system-1-decision-benchmark/v5/report.html](https://etsabary.github.io/system-1-decision-benchmark/v5/report.html)
- Download and reproducibility notes: [README](https://github.com/etsabary/system-1-decision-benchmark/blob/d2d1dd5b814a8663db2a683296ff227f76433351/README.md#download-and-reproducibility)
- Companion image benchmark: [github.com/etsabary/visual-decision-benchmark](https://github.com/etsabary/visual-decision-benchmark)

## Limits and data handling

Benchmark questions are synthetic and go to each provider on your key when rerun. Rankings depend on the author's question bank, inclusion cutoff and run dates; some costs are estimates where providers did not report charges.

## Review and maintenance

First reviewed 2026-10-16 as `etsabary/jev-1.14-comparison-benchmark` (commit d35fecc5bbb3); the maintainer has since renamed the repository to `system-1-decision-benchmark` (same repository, old URL redirects) and expanded it. Refreshed **2026-12-12** (Europe/Sofia) at [commit d2d1dd5b814a](https://github.com/etsabary/system-1-decision-benchmark/tree/d2d1dd5b814a8663db2a683296ff227f76433351). Inspected the README, LICENSE and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
