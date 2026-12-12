# LawOrMaker by Adib Sakhawat and Syed Rifat Raiyan (does a decision model judge the law or the lawmaker? Jev 1.14 among five models)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A research project that shows five commercial decision models, Jev 1.14 among them, the same masked text of 376 Bangladeshi acts and changes only a one-line enactment header (elected parliament vs military rule). It reports how repeal probabilities and legitimacy ratings shift with the header, with a placebo control, and publishes code, results and an interactive website. Paper not yet released.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sakhadib/LawOrMaker) |
| Maintainer | [Adib Sakhawat (sakhadib)](https://github.com/sakhadib) and Syed Rifat Raiyan. Independently curated. |
| Format | Python experiment scripts, results and a static website |
| Requirements | Python 3.10+; provider keys (OpenRouter and others) only to rerun model calls. Recorded results are in the repository. |
| License | [MIT (code); CC BY-SA 4.0 (data)](https://github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/run.py`](https://github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/scripts/run.py) at the pinned commit. |

## When to use

- Checking whether a decision model's judgement depends on who is said to have written a text, before using it on legal or policy documents.
- Mismatch: general accuracy rankings; it measures one kind of sensitivity on one legal corpus.

## How it works

`scripts/run.py` sends paired requests (same text, different header) to each model, including `typesafe/jev-1.14` (with a `--native` option for native choice/score), and `scripts/analyze.py` computes the paired effects, flip rates and placebo checks shown in the tables and figures. Integration evidence: [`scripts/run.py`](https://github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/scripts/run.py).

## Get started

Install the requirements and rerun the analysis on the recorded results.

```sh
git clone https://github.com/sakhadib/LawOrMaker.git && cd LawOrMaker
python3 -m venv .venv && . .venv/bin/activate
pip install -r scripts/requirements.txt
python scripts/analyze.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Interactive website: [sakhadib.github.io/LawOrMaker/](https://sakhadib.github.io/LawOrMaker/)
- Jev 1.14 run results: [github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/results/typesafe__jev-1.14/run_20261120_045117.json](https://github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/results/typesafe__jev-1.14/run_20261120_045117.json)
- Summary: [github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/analysis/summary.json](https://github.com/sakhadib/LawOrMaker/blob/6badc7a99d8cdb2badd361320cd91b8282749cd6/analysis/summary.json)

## Limits and data handling

Results are the authors' measurements (39,903 requests, about $2.21 reported), not reproduced here. Only public statute text was sent to the providers. Code MIT; data CC BY-SA 4.0.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 6badc7a99d8c](https://github.com/sakhadib/LawOrMaker/tree/6badc7a99d8cdb2badd361320cd91b8282749cd6). Inspected the README, LICENSE and `scripts/run.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
