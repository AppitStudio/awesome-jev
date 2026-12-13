# GOD-LLM Decisions by surajvs2710-stack (asks Jev and local Laya the same typed question and fuses their answers into one auditable verdict)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python CLI that sends every `choice`, `score` or `noul` question to both Jev (TypeSafe's API) and Laya (an open model on local CPU) with identical wording, fuses the two probability sets weighted by confidence, and escalates disagreements to a local Ollama adjudicator. Each decision is appended to a log as a certificate; by default it refuses a verdict when only one model answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/surajvs2710-stack/god-llm-decisions) |
| Maintainer | [surajvs2710-stack](https://github.com/surajvs2710-stack). Independently curated. |
| Format | Python CLI (single script) |
| Requirements | Python 3.10+, `TYPESAFE_API_KEY`, the `laya` package and checkpoint (see `install_laya.sh`), and Ollama for the adjudicator. |
| License | [Apache-2.0](https://github.com/surajvs2710-stack/god-llm-decisions/blob/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`god_decide.py`](https://github.com/surajvs2710-stack/god-llm-decisions/blob/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/god_decide.py) at the pinned commit. |

## When to use

- Decisions where you want a second, independent model and a logged record of when the two disagreed.
- Mismatch: latency-sensitive paths; each question waits on both models, and disputes add a local LLM call.

## How it works

`god_decide.py` has a `JevBackend` that calls TypeSafe's SDK (`jev-latest`) and a `LayaBackend` that loads `convaiinnovations/laya` locally; the fusion step computes the confidence-weighted average and the adjudicator sees both distributions on a dispute. `--allow-single` is needed to accept one model's answer. Integration evidence: [`god_decide.py`](https://github.com/surajvs2710-stack/god-llm-decisions/blob/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/god_decide.py).

## Get started

Install the requirements and Laya, set your TypeSafe key, then ask a question.

```sh
pip install -r requirements.txt && bash install_laya.sh
export TYPESAFE_API_KEY=...
python god_decide.py --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Engine: [github.com/surajvs2710-stack/god-llm-decisions/blob/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/god_decide.py](https://github.com/surajvs2710-stack/god-llm-decisions/blob/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/god_decide.py)
- Examples: [github.com/surajvs2710-stack/god-llm-decisions/tree/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/examples](https://github.com/surajvs2710-stack/god-llm-decisions/tree/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42/examples)

## Limits and data handling

Question text and state go to TypeSafe; Laya and the adjudicator run locally. Fused probabilities are a weighted average, not a calibrated score, and agreement between two models doesn't guarantee correctness. Small project (11 files).

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit bd3db86c4c0f](https://github.com/surajvs2710-stack/god-llm-decisions/tree/bd3db86c4c0f28bb1a6c2ae241e35cae06f89f42). Inspected the README, LICENSE and `god_decide.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
