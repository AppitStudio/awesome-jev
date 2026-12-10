# grounding-decision-probe by hbhaq (4,000 LLM-AggreFact grounding checks sent to Jev, two other decision models and GPT-6.1 Sol)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Harness, prompts, scorer and results of a probe run on 2026-12-10 (about $11 in API calls) asking whether a cheap decision model can replace a frontier LLM for checking that an AI-written claim is backed by its source. On the same 4,000 LLM-AggreFact checks, Jev 1.14 (78.6%), GPT-6.1 Sol (78.5%) and Gemini Decision 1 (78.0%) were statistically level and OpenAI Decisions trailed (75.6%); Jev and Gemini were well calibrated (ECE 0.05 and 0.04 versus 0.19 for Sol), 20 to 40 times cheaper and about 10 times faster, and nothing could auto-approve claims at a 2% error target.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hbhaq/grounding-decision-probe) |
| Maintainer | [hbhaq](https://github.com/hbhaq). Independently curated. |
| Format | Python harness + results and PDF report |
| Requirements | Python with `uv` (or Docker) and keys for each model you rerun (`TYPESAFE_API_KEY` for Jev). |
| License | [MIT](https://github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`probe/adapters/__init__.py`](https://github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/probe/adapters/__init__.py) at the pinned commit. |

## When to use

- Teams deciding whether a decision model can sit in front of human review for grounding or fact checks.
- Mismatch: a general accuracy leaderboard; it is one benchmark run on one day.

## How it works

`probe/adapters/__init__.py` posts grounding questions to `https://api.typesafe.ai/v1/systemone` alongside the other vendors' adapters; the scorer computes accuracy, calibration, automation rates, cost and latency from the cached answers. Integration evidence: [`probe/adapters/__init__.py`](https://github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/probe/adapters/__init__.py).

## Get started

Clone the repository and read the report, or rerun the probe with your own keys.

```sh
git clone https://github.com/hbhaq/grounding-decision-probe
cd grounding-decision-probe && uv sync
export TYPESAFE_API_KEY=...
# see README for the probe CLI
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Report (PDF): [github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/docs/report/grounding-checks-report.pdf](https://github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/docs/report/grounding-checks-report.pdf)
- README summary: [github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/README.md](https://github.com/hbhaq/grounding-decision-probe/blob/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746/README.md)

## Limits and data handling

One benchmark (LLM-AggreFact), one run; hosted models can change under the same name. The automation results depend on the share of bad claims in your traffic, as the report notes. Prices are pinned to 2026-12-09.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 3151f4a0061d](https://github.com/hbhaq/grounding-decision-probe/tree/3151f4a0061da6b5d4fe1709bf93782fd7739835ea6b4d8a5c2c0ac1d6b24746). Inspected the README, LICENSE and `probe/adapters/__init__.py` at the pinned commit; the probe was not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
