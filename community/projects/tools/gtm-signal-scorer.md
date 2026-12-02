# signal-scorer by Dylan Baker (hiring-signal account scoring for an end-user-computing sales motion, with a Jev classifier and evals)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Pipeline that turns job postings into a scored, routed account list for a sales team selling end-user-computing products. It sources postings, dedupes them and runs a free rules pass, then Jev classifies only the postings that name the relevant products or scope; quotes must appear verbatim and claims are cross-checked before accounts are tiered and routed to SDR, partner or account-manager queues. In one run 40% of keyword matches were rejected as noise and the classifier cost $0.012 in total; a holdout eval compares Jev with a generative LLM scorer. A live demo scores any pasted posting.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xdylanbaker/gtm-signal-scorer) |
| Maintainer | [Dylan (xdylanbaker)](https://github.com/xdylanbaker). Independently curated. |
| Format | Python CLI + small web demo |
| Requirements | Python with uv; a TypeSafe API key (and an OpenRouter key only for the LLM comparison scorer). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/signal_scorer/jev.py`](https://github.com/xdylanbaker/gtm-signal-scorer/blob/fab606f7657011466c34e7a8fce02828f1beaa38/src/signal_scorer/jev.py) at the pinned commit. |

## When to use

- GTM engineers who want an evaluated, cheap classifier for buying-intent signals in job postings.
- Mismatch: other markets without re-tuning; the questions target EUC products.

## How it works

`src/signal_scorer/jev.py` posts each flagged posting to `https://api.typesafe.ai/v1/systemone` with the pinned `jev-1.14.0` (thresholds were tuned on that version). Integration evidence: [`src/signal_scorer/jev.py`](https://github.com/xdylanbaker/gtm-signal-scorer/blob/fab606f7657011466c34e7a8fce02828f1beaa38/src/signal_scorer/jev.py).

## Get started

Install, add keys and run a small test, then the evals.

```sh
git clone https://github.com/xdylanbaker/gtm-signal-scorer && cd gtm-signal-scorer
uv venv && uv pip install -e '.[dev]'
cp .env.example .env              # TYPESAFE_API_KEY
signal-scorer run --limit 5
signal-scorer eval --split holdout
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [omnissa.dylan.md](https://omnissa.dylan.md)
- Results table: [github.com/xdylanbaker/gtm-signal-scorer#readme](https://github.com/xdylanbaker/gtm-signal-scorer#readme)

## Limits and data handling

Job posting text goes to TypeSafe. Built as a sample project for a job application; results are from one run. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit fab606f76570](https://github.com/xdylanbaker/gtm-signal-scorer/tree/fab606f7657011466c34e7a8fce02828f1beaa38). Inspected the README, licence status (no licence file) and `src/signal_scorer/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
