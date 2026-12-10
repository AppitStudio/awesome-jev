# fight-decisions-lab by kevinofsydney (can Jev, Gemini Decision 1 or GPT-6 Luna Decisions predict UFC fights? A backtest on 7,018 bouts)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A backtest that gives three decision models the pre-fight statistics (49 per fighter, anonymised as A and B) for 7,018 UFC bouts and asks who wins, how and in which round. All three beat a coin flip on 4,374 test bouts (Jev 1.14 59.5%, GPT-6 Luna Decisions 60.4%, Gemini Decision 1 60.7%) but trail the closing betting line (67.3%) and a simple statistical model (62.0%); only Gemini's probabilities were usable as given, and Jev was overconfident at 90%+. A side test found Jev recalls historical fights from names alone. Total cost $2.73 for 22,054 requests; includes forward predictions for an upcoming card.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kevinofsydney/fight-decisions-lab) |
| Maintainer | [kevinofsydney](https://github.com/kevinofsydney). Independently curated. |
| Format | Python lab (uv) + saved JSONL runs, charts and notebook |
| Requirements | Python with `uv` and an `OPENROUTER_API_KEY` for live runs; the saved runs and summary can be read without a key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lab/run.py`](https://github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/lab/run.py) at the pinned commit. |

## When to use

- Anyone weighing decision models for probabilistic forecasting, or checking how calibrated Jev's probabilities are outside classification.
- Mismatch: betting advice; the models trail the market and add nothing it does not already know.

## How it works

`lab/run.py` sends one request per bout to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, default model `typesafe/jev-1.14`) with the bout as `state` and three Choice questions; `lab/score.py` and `lab/summary.py` compute accuracy, log loss, Brier and calibration from the saved runs in `runs/`. Integration evidence: [`lab/run.py`](https://github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/lab/run.py).

## Get started

Install with uv, freeze the bout table, dry-run to see a request and cost estimate, then run or just read the saved results.

```sh
git clone https://github.com/kevinofsydney/fight-decisions-lab && cd fight-decisions-lab
uv sync && cp .env.example .env   # add OPENROUTER_API_KEY
uv run python -m lab.run --dry-run
uv run python -m lab.summary
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Findings and charts: [github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/README.md](https://github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/README.md)
- Lab notebook: [github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/docs/NOTEBOOK.md](https://github.com/kevinofsydney/fight-decisions-lab/blob/1c47c853d0d721e4aa568a655a718144d29b16cf/docs/NOTEBOOK.md)

## Limits and data handling

One sport, one run per model; hosted models can change under the same name. The memorisation finding means historical backtests can flatter models that saw the outcomes. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 1c47c853d0d7](https://github.com/kevinofsydney/fight-decisions-lab/tree/1c47c853d0d721e4aa568a655a718144d29b16cf). Inspected the README, the repository root (no licence file) and `lab/run.py` at the pinned commit; the backtest was not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
