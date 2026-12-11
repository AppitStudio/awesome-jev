# Toolbox and Its Limits (CSE 598 course project: how Jev, Laya and an LLM pick the right tool as the tool list grows from 5 to 77 on Banking77)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A course project that treats each of Banking77's 77 intents as a tool and measures tool-selection accuracy and confidence for Jev, the local Laya router and an LLM baseline (GPT-5.6 Luna) at 5, 10, 20, 40 and 77 candidate tools, plus a confidence-based fallback to the LLM. In the committed results (1,000 cases per model), Jev's accuracy fell from 95.5% at 5 tools to 80.5% at 77 (89.3% overall, AUROC 0.89, median 85 ms), close to the LLM (92.3% overall, about 1.3 s), while Laya fell to 36%. Raw predictions are committed, so the analysis reruns without keys; a demo banking agent routes with Jev or Laya first.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/atigoymas/DL_Tool_Routing_Evaluation) |
| Maintainer | [atigoymas](https://github.com/atigoymas) (CSE 598 Group 5). Independently curated. |
| Format | Python evaluation harness + Next.js demo |
| Requirements | Python 3.12. Re-running Jev needs `TYPESAFE_API_KEY` (`typesafe-sdk`); the LLM baseline needs a course service token. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`models/jev.py`](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/models/jev.py) at the pinned commit. |

## When to use

- Estimating how far Jev's tool-routing accuracy and confidence hold up as an agent's tool list grows, and where an LLM fallback pays off.
- Mismatch: reuse as a library; it's a course project with 100 test messages.

## How it works

`models/jev.py` calls `system_one` from `typesafe-sdk` with a Choice question over the candidate tools and reads `answer.choice` and `answer.confidence`; `analyze.py` computes accuracy, calibration, AUROC and fallback thresholds chosen on a validation split. Integration evidence: [`models/jev.py`](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/models/jev.py).

## Get started

Reproduce the report numbers from the committed predictions without any keys.

```sh
git clone https://github.com/atigoymas/DL_Tool_Routing_Evaluation.git && cd DL_Tool_Routing_Evaluation
pip install -r requirements.txt
python analyze.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Committed summary: [github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/results/summary.json](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/results/summary.json)
- Raw runs: [github.com/atigoymas/DL_Tool_Routing_Evaluation/tree/32971a30d75974430ca4f06a6e331014d933aa9e/results/runs](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/tree/32971a30d75974430ca4f06a6e331014d933aa9e/results/runs)
- Fallback agent: [github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/models/fallback_agent.py](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/blob/32971a30d75974430ca4f06a6e331014d933aa9e/models/fallback_agent.py)

## Limits and data handling

100 Banking77 test messages, one seed, short one-sentence tool descriptions. No licence file, so reuse rights are not granted. Re-running sends Banking77 messages to TypeSafe.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 32971a30d759](https://github.com/atigoymas/DL_Tool_Routing_Evaluation/tree/32971a30d75974430ca4f06a6e331014d933aa9e). Inspected the README, the repository root (no licence file) and `models/jev.py` at the pinned commit; nothing was installed or run on the review host. Accuracy figures were read from the committed `results/summary.json`. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
