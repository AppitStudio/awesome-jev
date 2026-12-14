# Jev vs Claude routing benchmark by wisamulhaq (same 784-message routing task for Jev 1.14 and Claude Opus 4.7: accuracy, consistency, calibration, cost and fixability)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A reproducible head-to-head on one support-routing task (four routes for a fictional SaaS, with clear, ambiguous, adversarial and prompt-injection messages). Both systems get byte-identical instructions; the harness measures accuracy, repeat, paraphrase and option-order consistency, calibration, cost, latency, and how easily wrong answers can be diagnosed and fixed. The author reports equal accuracy, with Jev far cheaper, faster and better calibrated, and Claude easier to debug.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wisamulhaq/jev-vs-claude-routing) |
| Maintainer | [wisamulhaq](https://github.com/wisamulhaq). Independently curated. |
| Format | Python benchmark harness with a labelled dataset |
| Requirements | Python 3.11+. `JEV_API_KEY` (TypeSafe) and `ANTHROPIC_API_KEY` for live runs; the acceptance tests and analysis scripts need no keys. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`runners/jev_adapter.py`](https://github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/runners/jev_adapter.py) at the pinned commit. |

## When to use

- Teams deciding whether a routing or triage step should move from a general LLM to Jev, who want a ready harness they can point at their own routes and data.
- Mismatch: a general ranking of models; it is one synthetic domain, one LLM, and the author's own labels.

## How it works

`runners/jev_adapter.py` sends each message to TypeSafe's System One API (`api.typesafe.ai/v1/systemone`, pinned `jev-1.14.0`) as one Choice question; a matching Claude runner uses a forced tool call. Runs interleave both systems item by item, are resumable, and write a manifest with dataset and prompt hashes. Integration evidence: [`runners/jev_adapter.py`](https://github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/runners/jev_adapter.py).

## Get started

Run the free acceptance tests first; the README lists a one-call live check (about $0.02) and a smoke run (about $2) before the full runs.

```sh
git clone https://github.com/wisamulhaq/jev-vs-claude-routing.git
cd jev-vs-claude-routing
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q          # no API calls
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Full protocol and caveats: [github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/docs/experiment_design.md](https://github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/docs/experiment_design.md)
- Dataset (784 items): [github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/data/routing_dataset.csv](https://github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/data/routing_dataset.csv)
- Shared routes and tie-break rules: [github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/data/routes.json](https://github.com/wisamulhaq/jev-vs-claude-routing/blob/d76b120cae5f384584682624b79c51afe2fc93fc/data/routes.json)

## Limits and data handling

Headline numbers in the README come from the author's runs; raw results and reports are git-ignored, so they cannot be re-checked without paying for new runs. Live runs send messages to TypeSafe and Anthropic. No LICENSE file, so the code and data are readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit d76b120cae5f](https://github.com/wisamulhaq/jev-vs-claude-routing/tree/d76b120cae5f384584682624b79c51afe2fc93fc). Inspected the README, LICENSE status and `runners/jev_adapter.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
