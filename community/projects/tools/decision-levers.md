# decision-levers by Benjamin Jacob Bodner (paper and code on what makes typed decision models like Jev better or worse)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Independent research paper, "Rules of Thumb for Decision Models: What Makes Performance Better (or Worse)", with starter code for its do's and don'ts and the evaluation steps that separate a real effect from noise. Tested levers include question wording, option descriptions and examples retrieved per request. The `reproduce/` folder holds the research code, analysis plans, SHA-256 freeze manifests and aggregate tables; 300 of the paper's numbers can be checked offline without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/BjBodner/decision-levers) |
| Maintainer | [Benjamin Jacob Bodner](https://github.com/BjBodner). Independently curated. |
| Format | Python package + paper (PDF) |
| Requirements | Python; your own TypeSafe key to re-run live experiments (the original spend was about $95). |
| License | [Apache-2.0](https://github.com/BjBodner/decision-levers/blob/fd3b27b671ecf4972ad19f7e3edf97110b9d519c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision_levers/backends.py`](https://github.com/BjBodner/decision-levers/blob/fd3b27b671ecf4972ad19f7e3edf97110b9d519c/decision_levers/backends.py) at the pinned commit. |

## When to use

- Developers tuning requests to Jev or similar decision models.
- Mismatch: claims about other model families; results are for the models tested and may drift.

## How it works

`decision_levers/backends.py` sends requests to the TypeSafe System One API (`https://api.typesafe.ai/v1/systemone`); a mock backend runs the tests without a key. Integration evidence: [`decision_levers/backends.py`](https://github.com/BjBodner/decision-levers/blob/fd3b27b671ecf4972ad19f7e3edf97110b9d519c/decision_levers/backends.py).

## Get started

Install the package and run the offline number check.

```sh
git clone https://github.com/BjBodner/decision-levers && cd decision-levers
pip install -e ".[dev]"
python reproduce/check_paper_numbers.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paper PDF: [github.com/BjBodner/decision-levers/tree/main/paper](https://github.com/BjBodner/decision-levers/tree/main/paper)
- Reproduce: [github.com/BjBodner/decision-levers/blob/main/reproduce/README.md](https://github.com/BjBodner/decision-levers/blob/main/reproduce/README.md)

## Limits and data handling

Not affiliated with TypeSafe (per the author). Raw model outputs and some private synthetic datasets are not released. Findings are the author's own.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit fd3b27b671ec](https://github.com/BjBodner/decision-levers/tree/fd3b27b671ecf4972ad19f7e3edf97110b9d519c). Inspected the README, LICENSE and `decision_levers/backends.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
