# Jev SciFact claim check by aleksandryessin (does a cited abstract support the claim? Jev vs local and hosted LLMs on 90 SciFact pairs)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A small, reproducible pilot: Jev 1.14 labels 90 SciFact claim–abstract pairs as supports, refutes or not enough info, next to Gemma 4 12B, two Qwen models and GPT-6 Luna. It freezes a confidence threshold on separate tuning pairs before scoring, reports how many automatic confirmations were right, and ships every prediction so the numbers can be re-checked offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aleksandryessin/jev-scifact-eval) |
| Maintainer | [aleksandryessin](https://github.com/aleksandryessin). Independently curated. |
| Format | Python scripts and published run data |
| Requirements | Python 3.10+ (standard library only) to re-check the published results offline; `TYPESAFE_API_KEY` only for fresh Jev runs, Ollama for the local baselines. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`eval.py`](https://github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/eval.py) at the pinned commit. |

## When to use

- Teams thinking about using Jev to gate citations or fact-check claims who want a worked example of picking a deferral threshold before trusting automatic confirmations.
- Mismatch: ranking models; the author notes that a two- or three-answer gap on 90 pairs says little, and retrieval was out of scope.

## How it works

`eval.py` sends each claim and abstract to TypeSafe's System One API (`jev-1.14.0`) as a three-option `choice` question and records the probabilities; `compare.py` recomputes the threshold, accuracy, macro F1 and cost from the saved runs. Integration evidence: [`eval.py`](https://github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/eval.py).

## Get started

Re-check the published numbers offline, with no keys or downloads.

```sh
git clone https://github.com/aleksandryessin/jev-scifact-eval.git
cd jev-scifact-eval
python3 compare.py
python3 -m unittest -q test_eval.py test_comparison.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Five-model results: [github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/comparison/report.json](https://github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/comparison/report.json)
- All 90 predictions: [github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/comparison/pairs.csv](https://github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/comparison/pairs.csv)
- Protocol and labels: [github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/scifact-v1/protocol.json](https://github.com/aleksandryessin/jev-scifact-eval/blob/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f/runs/scifact-v1/protocol.json)

## Limits and data handling

Single small pilot (90 evaluation pairs, 45 tuning pairs) by one author; the Qwen and Luna runs were follow-ups after the pilot results were known. Fresh runs send claims and abstracts to TypeSafe (and OpenAI for Luna). No LICENSE file, so the code and data are readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 5a17ea21fc72](https://github.com/aleksandryessin/jev-scifact-eval/tree/5a17ea21fc72f80de8b06d4a47d76da1f9bfb66f). Inspected the README, LICENSE status and `eval.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
