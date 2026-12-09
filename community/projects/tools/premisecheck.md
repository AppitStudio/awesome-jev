# PremiseCheck by OpenLAIR (fact-checking peer-review comments: an LLM lists each comment's premises and a decision model such as Jev checks them against the paper)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code and the ReviewFact benchmark for the paper "PremiseCheck: efficient fact-checking of human and AI peer reviews" (arXiv 2610.21046). An LLM rewrites a review comment as explicit premises without reading the paper; a small decision model then checks each premise against the paper and the comment is scored by its weakest premise, so only the decision model reads the long paper. The decision step runs on the self-served open-weight Kev-27B by default or on TypeSafe Jev via OpenRouter (`jev()`), with per-run cost reporting and resumable caches.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OpenLAIR/PremiseCheck) |
| Maintainer | [OpenLAIR](https://github.com/OpenLAIR) (Lehigh University). Independently curated. |
| Format | Python package and CLI, with benchmark data |
| Requirements | Python 3.10+, an OpenAI-compatible endpoint for the decomposer, and `OPENROUTER_API_KEY` for Jev (or a Kev-27B server). |
| License | [MIT](https://github.com/OpenLAIR/PremiseCheck/blob/6224799c2cc9480b6ccb827ec57545f83e769ddb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`premisecheck/decision.py`](https://github.com/OpenLAIR/PremiseCheck/blob/6224799c2cc9480b6ccb827ec57545f83e769ddb/premisecheck/decision.py) at the pinned commit. |

## When to use

- Researchers and conference tooling builders who want a cheap first pass that flags review comments likely to misstate the paper.
- Mismatch: judging the quality or fairness of a review; it scores factual premises only, and the README's results are the authors' own.

## How it works

`premisecheck/decision.py` defines the decision-model clients: `jev()` calls OpenRouter's decisions endpoint with `typesafe/jev-1.13-20260917` and records the reported cost; `kev()` targets a TypeSafe-compatible `/v1/systemone` server. Integration evidence: [`premisecheck/decision.py`](https://github.com/OpenLAIR/PremiseCheck/blob/6224799c2cc9480b6ccb827ec57545f83e769ddb/premisecheck/decision.py).

## Get started

Install the package, set the decomposer and OpenRouter keys, then build a `PremiseCheck` with `jev()` instead of `kev()`.

```sh
git clone https://github.com/OpenLAIR/PremiseCheck
cd PremiseCheck
pip install -e .
# in Python: PremiseCheck(LLM(), jev(), field="nlp", decomposer="gpt-5.5")
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Python example: [github.com/OpenLAIR/PremiseCheck/blob/6224799c2cc9480b6ccb827ec57545f83e769ddb/examples/example.py](https://github.com/OpenLAIR/PremiseCheck/blob/6224799c2cc9480b6ccb827ec57545f83e769ddb/examples/example.py)
- Paper: [arxiv.org/abs/2610.21046](https://arxiv.org/abs/2610.21046)

## Limits and data handling

Paper text (first 24k tokens) and premises go to the decision-model provider; the comment goes to the decomposer LLM. Accuracy claims are the authors' and were not reproduced here.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 6224799c2cc9](https://github.com/OpenLAIR/PremiseCheck/tree/6224799c2cc9480b6ccb827ec57545f83e769ddb). Inspected the README, the MIT LICENSE, `premisecheck/decision.py` and `examples/example.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
