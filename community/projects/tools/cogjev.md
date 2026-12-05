# CogJev by Dengzhe Hou (benchmark of what System One decision models, including Jev 1.14, can and cannot do on 24 cognitive experiments)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, task catalogue and results for the arXiv paper 2611.00911 (formerly S1CogBench): 24 established cognitive tasks in 27 evaluation modes, scored separately on predicting human choices, acting in the task and reporting explicit probabilities. Seven open models are evaluated locally, and an API extension evaluates Jev 1.14 and Claude models; Jev completes all 27 modes. A CPU smoke run reproduces every mode's runner and scorer in about two minutes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dengzhe-hou/CogJev) |
| Maintainer | [Dengzhe Hou](https://github.com/dengzhe-hou) and S1CogBench contributors. Independently curated. |
| Format | Python benchmark package + results (CSV/JSON) + paper materials |
| Requirements | Python 3.12; public task data fetched by script; an OpenRouter key only to make new Jev calls. |
| License | [MIT](https://github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`docs/API_EXTENSION.md`](https://github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/docs/API_EXTENSION.md) at the pinned commit. |

## When to use

- Researchers comparing decision models with LLMs and human data on classic cognitive tasks, or adding their own model through the adapter guide.
- Mismatch: an app or production tool; this is research code and results.

## How it works

`docs/API_EXTENSION.md` documents the Jev runs: OpenRouter routes `typesafe/jev-1.14` to the recorded `jev-1.14-20261014` snapshot, Jev's native choice is the executed action and its probabilities are normalised; `examples/templates/decision_api_choice.py` is the adapter template. Integration evidence: [`docs/API_EXTENSION.md`](https://github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/docs/API_EXTENSION.md).

## Get started

Install the CPU environment, fetch the public sources and run the smoke check.

```sh
git clone https://github.com/dengzhe-hou/CogJev && cd CogJev
python3.12 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/fetch_public_sources.py all
python -m s1cogbench eval --smoke --output runs/smoke
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paper: [arxiv.org/abs/2611.00911](https://arxiv.org/abs/2611.00911)
- Results table: [github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/results/latest/table2.csv](https://github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/results/latest/table2.csv)
- Add a model: [github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/docs/ADD_MODEL.md](https://github.com/dengzhe-hou/CogJev/blob/d31a96d6b6af37b94c48d52367ffd677fe8b7e29/docs/ADD_MODEL.md)

## Limits and data handling

New Jev calls go through OpenRouter. Some data sources are gated (Psych-101-test) and keep their own terms; the MIT licence covers the original project software.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit d31a96d6b6af](https://github.com/dengzhe-hou/CogJev/tree/d31a96d6b6af37b94c48d52367ffd677fe8b7e29). Inspected the README, LICENSE and `docs/API_EXTENSION.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
