# Tie blindness by exebyt3 (when Jev and six LLMs are forced to break an exact tie, option order picks the winner; an explicit "tie" answer fixes it for Jev)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark of position bias on exact ties: 79 tied pairs (40 workplace scenarios, 39 label-only) out of 120, run on Jev 1.14 and 1.13, Qwen4-Max, Qwen4-35B-A3B, GLM-5.4 (low and high reasoning), Inkling-2-Mini and GPT-4o-mini. Swapping text order shifted Jev 1.14 by +42.0 percentage points toward the first-mentioned option, while answer-list order moved it -4.6 points; GLM-5.4 with high reasoning flipped on all 79 ties. Adding a "tie" option let Jev catch 50/50 ties in every position and 48/48 across six languages with 0/80 false ties; Jev's Score scale and averaging two reversed calls also helped. Jev still picked the better option in 100% of runs with a 0.5%–50% real advantage. All 10,412 logged calls, data and stdlib-only scripts are included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/exebyt3/tie-blindness) |
| Maintainer | [exebyt3](https://github.com/exebyt3) ([@exebyteness](https://x.com/exebyteness) on X). Independently curated. |
| Format | Python scripts (stdlib only) + data and figures |
| Requirements | Python 3.10+ and `OPENROUTER_API_KEY` to rerun (ImageMagick optional for charts). Rerunning makes paid calls; the logged results can be read without a key. |
| License | [MIT](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/exebyteness/status/2131055496903729169)). |
| Jev evidence | [`scripts/run_benchmark.py`](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/scripts/run_benchmark.py) at the pinned commit. |

## When to use

- Designing Jev Choice questions where options may be genuinely equal (vendors, servers, candidates).
- Mismatch: general accuracy rankings; this measures one failure mode on synthetic pairs.

## How it works

`scripts/run_benchmark.py` posts Choice questions to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) for Jev and compares them with LLMs constrained to a JSON enum, estimating their probabilities from logprobs. Follow-up scripts test tie options, Score, multi-way choices, languages and paraphrases. Integration evidence: [`scripts/run_benchmark.py`](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/scripts/run_benchmark.py).

## Get started

Read the README and the logged results, or rerun a script in a scratch directory.

```sh
git clone https://github.com/exebyt3/tie-blindness && cd tie-blindness
repo="$PWD"; scratch="$(mktemp -d)"; cp data/pairs.json "$scratch/"
export OPENROUTER_API_KEY=...
(cd "$scratch" && python3 "$repo/scripts/run_benchmark.py")
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results summary with uncertainty ranges: [github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/data/audit_stats_summary.json](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/data/audit_stats_summary.json)
- Dataset: [github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/data/pairs.json](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/data/pairs.json)
- Russian report: [github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/REPORT_RU.md](https://github.com/exebyt3/tie-blindness/blob/0624ebfa5602e816f846e21ea9f3df9999814ab6/REPORT_RU.md)

## Limits and data handling

The author's own runs through OpenRouter on synthetic pairs; LLM probabilities are logprob estimates, not native calibrated outputs. A Russian report is included. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 0624ebfa5602](https://github.com/exebyt3/tie-blindness/tree/0624ebfa5602e816f846e21ea9f3df9999814ab6). Inspected the README, LICENSE and `scripts/run_benchmark.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
