# ScalpBench by Tideline (a closed-loop benchmark that has System One decision models, Jev 1.14 among them, trade normalised 1-minute market episodes and scores return, risk, calibration and speed)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark and public leaderboard for decision models. Each model steps through 720 one-minute steps of gold, silver, Bitcoin and Nasdaq-100 episodes, with names and dates stripped and prices rescaled, plus a mirror-image copy of every episode so a model that always buys loses on the mirror set. At each step it answers an action choice, a position-size score and a yes/no on whether to act, and pays spread and latency slippage. Results compare Jev 1.14 with Gemini Decision 1, GPT-6 Luna Decisions, Liquid d1.2 Ultra, Cloudflare Clef and others; in v1.0 Jev 1.14 had the fastest median latency (577 ms).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tideline-sh/scalping-benchmark) |
| Maintainer | [Tideline (tideline-sh)](https://github.com/tideline-sh). Independently curated. |
| Format | Python benchmark harness + web leaderboard (scalpbench.org) |
| Requirements | Python 3; a TypeSafe API key (and other providers' keys) to rerun models; committed results can be inspected without keys. |
| License | [MIT](https://github.com/tideline-sh/scalping-benchmark/blob/5d5a949321adbb84dbfbb7588f6b691b687f0b57/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scalpbench/providers.py`](https://github.com/tideline-sh/scalping-benchmark/blob/5d5a949321adbb84dbfbb7588f6b691b687f0b57/scalpbench/providers.py) at the pinned commit. |

## When to use

- Researchers comparing decision models on sequential, calibrated choices with costs attached.
- Mismatch: trading; the maintainer says it is for AI systems research only and is not financial advice.

## How it works

`scalpbench/providers.py` sends each step's market state with `choice`, `score` and `noul` questions to `https://api.typesafe.ai/v1/systemone` for TypeSafe models (with OpenRouter and Google Decisions adapters for others) and records latency and probabilities for scoring. Integration evidence: [`scalpbench/providers.py`](https://github.com/tideline-sh/scalping-benchmark/blob/5d5a949321adbb84dbfbb7588f6b691b687f0b57/scalpbench/providers.py).

## Get started

Add your provider keys to `.env` and run the benchmark for the models you want to compare.

```sh
git clone https://github.com/tideline-sh/scalping-benchmark.git && cd scalping-benchmark
cp .env.example .env   # JEV_API_KEY=... and other provider keys
python3 -m scalpbench run --models typesafe-jev-1.14 google-gemini-decision-1
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Leaderboard: [scalpbench.org](https://scalpbench.org)
- Leaderboard data: [github.com/tideline-sh/scalping-benchmark/blob/5d5a949321adbb84dbfbb7588f6b691b687f0b57/results/leaderboard_v1.json](https://github.com/tideline-sh/scalping-benchmark/blob/5d5a949321adbb84dbfbb7588f6b691b687f0b57/results/leaderboard_v1.json)

## Limits and data handling

Market state goes to each provider you run. Rankings are the maintainer's own on 24 episodes and depend on their scoring weights. Results are a benchmark, not a trading signal.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 5d5a949321ad](https://github.com/tideline-sh/scalping-benchmark/tree/5d5a949321adbb84dbfbb7588f6b691b687f0b57). Inspected the README, LICENSE and `scalpbench/providers.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
