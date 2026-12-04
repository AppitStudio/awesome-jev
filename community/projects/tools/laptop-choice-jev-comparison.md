# Multi-criteria laptop choice by Вячеслав Карасев (Jev 1.14, Qwen3.8-27B and nine classical decision methods ranking the same ten laptops)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A Russian-language experiment that compares how Jev 1.14, Qwen3.8-27B and nine classical multi-criteria decision methods choose and rank ten laptops from the Laptop Price dataset under several scenarios (such as a weight limit), reporting pick frequencies, constraint violations, Pareto hits and Kendall τ-b agreement. Saved results replay offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/slavikfish03/comparison-jev) |
| Maintainer | [Вячеслав Карасев (slavikfish03)](https://github.com/slavikfish03). Independently curated. |
| Format | Python scripts + Dockerfile |
| Requirements | Python 3.12+; `JEV_API_KEY` and `OPENROUTER_API_KEY` only for live runs. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`models.py`](https://github.com/slavikfish03/comparison-jev/blob/e9d72b98c864800fcc102beaa91645cd47102f27/models.py) at the pinned commit. |

## When to use

- Researchers comparing decision models with classical MCDM methods on a small, reproducible choice task.
- Mismatch: a shopping assistant.

## How it works

`models.py` sends each scenario to `https://api.typesafe.ai/v1/systemone` (`jev-1.14.0`) and checks the returned model and answer type; `rankings.py` builds Jev's ranks from mean choice probabilities. Integration evidence: [`models.py`](https://github.com/slavikfish03/comparison-jev/blob/e9d72b98c864800fcc102beaa91645cd47102f27/models.py).

## Get started

Replay the saved results offline, or run live with keys.

```sh
git clone https://github.com/slavikfish03/comparison-jev && cd comparison-jev
python main.py --scenario allow_200g        # saved results, no network
python rankings.py --scenario work
python main.py --live --scenario allow_200g --repeats 1   # needs keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Saved data: [github.com/slavikfish03/comparison-jev/tree/e9d72b98c864800fcc102beaa91645cd47102f27/data](https://github.com/slavikfish03/comparison-jev/tree/e9d72b98c864800fcc102beaa91645cd47102f27/data)

## Limits and data handling

Scenario text goes to TypeSafe and OpenRouter on live runs. Ten items and the author's own runs; README in Russian. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit e9d72b98c864](https://github.com/slavikfish03/comparison-jev/tree/e9d72b98c864800fcc102beaa91645cd47102f27). Inspected the README, licence status (no licence file) and `models.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
