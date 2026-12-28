# InstinctBench

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Open benchmark of System One models for finance: 1.4 million decisions of 92 kinds from filings, rules, markets and courts, with a leaderboard, per-model report cards and a CLI, including results for TypeSafe Jev versions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/naturalintell/instinctbench) |
| Maintainer | [naturalintell](https://github.com/naturalintell). Independently curated. |
| Format | Python package and CLI, Apache-2.0 code; CC BY 4.0 questions, labels and results |
| Requirements | Python; pip install -e . from a checkout. Scoring your own model needs that model's access. |
| License | [Apache-2.0](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [instinctbench/models.py](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/instinctbench/models.py) at the pinned commit. |

## When to use

- You want to compare System One models such as Jev on finance and legal decisions with answers no model wrote.
- You want per-model report cards with failed items.

## How it works

Task families generate decisions whose answers come from publisher fields, arithmetic, injected errors or later records. instinctbench/models.py lists evaluated models including jev-1.16.0, jev-1.14.0 and jev-1.13.0, and results/cards holds a report card per model. Integration evidence: [instinctbench/models.py](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/instinctbench/models.py) at the pinned commit.

## Get started

```sh
pip install -e .
python -m instinctbench leaderboard
python -m instinctbench card jev-1.16.0
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/README.md)
- CITATION.cff: [CITATION.cff](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/CITATION.cff)
- Jev integration: [instinctbench/models.py](https://github.com/naturalintell/instinctbench/blob/5c3444a130b594f5168a6207fa084bc772f15ec1/instinctbench/models.py)

## Limits and data handling

The README notes that no finance or legal expert has read the items built from real errors. One family, pension_funding_status, is limited to non-commercial use; source records keep their publishers' terms. Leaderboard numbers are the project's own.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 5c3444a130b5](https://github.com/naturalintell/instinctbench/tree/5c3444a130b594f5168a6207fa084bc772f15ec1). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
