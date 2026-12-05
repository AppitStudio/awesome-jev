# Indic-Bench rubric grading by CRASH Lab (preprint code: Jev 1.14 and other decision models against an LLM judge and physicians on medical-conversation rubrics)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code and released scores for a preprint from CRASH Lab (Koita Centre for Digital Health, Ashoka University). It compares seven decision models and two LLM judges with physician grading of 8,496 rubric items from 180 simulated doctor–patient conversations on 10 rare diseases in six languages. The README reports Jev 1.14 agreeing with physicians on 98.0% of evaluations versus 94.0% for Gemini 3.8 Flash, at $0.21 versus $15.00 for all 180 conversations.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CRASH-Lab/indic-bench) |
| Maintainer | [CRASH Lab, Ashoka University](https://github.com/CRASH-Lab). Independently curated. |
| Format | Python research pipeline + released scores (CC BY 4.0) |
| Requirements | Python 3.10+; tests and table rebuilds need no keys; an OpenRouter key (or `JEV_*` overrides) for new Jev calls. |
| License | [MIT](https://github.com/CRASH-Lab/indic-bench/blob/ab1199e15a19be3022c8ac6b13d68f9264202310/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision_models_pipeline/jev_client.py`](https://github.com/CRASH-Lab/indic-bench/blob/ab1199e15a19be3022c8ac6b13d68f9264202310/decision_models_pipeline/jev_client.py) at the pinned commit. |

## When to use

- Researchers and health-AI teams weighing decision models as cheap rubric graders against LLM judges, with physician labels as the reference.
- Mismatch: grading your own transcripts out of the box; the conversation transcripts, rubrics and cases are not released.

## How it works

`decision_models_pipeline/jev_client.py` asks one typed question per rubric item through OpenRouter's decisions endpoint (`typesafe/jev-1.14`), or TypeSafe's `/v1/systemone` directly when configured; `run_decision_models.py` and `build_comparison_sheet.py` score against the physician labels. Integration evidence: [`decision_models_pipeline/jev_client.py`](https://github.com/CRASH-Lab/indic-bench/blob/ab1199e15a19be3022c8ac6b13d68f9264202310/decision_models_pipeline/jev_client.py).

## Get started

Clone the `public` branch, install and run the offline tests.

```sh
git clone -b public https://github.com/CRASH-Lab/indic-bench && cd indic-bench
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,analysis]"
pytest   # offline, no API keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decision-model pipeline: [github.com/CRASH-Lab/indic-bench/blob/public/decision_models_pipeline/README.md](https://github.com/CRASH-Lab/indic-bench/blob/public/decision_models_pipeline/README.md)
- Datasheet: [github.com/CRASH-Lab/indic-bench/blob/public/data/README.md](https://github.com/CRASH-Lab/indic-bench/blob/public/data/README.md)

## Limits and data handling

Transcripts, rubrics and patient cases are withheld to avoid contamination; only scores and labels are released (CC BY 4.0). Preprint; venue and arXiv ID not yet published.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit ab1199e15a19](https://github.com/CRASH-Lab/indic-bench/tree/ab1199e15a19be3022c8ac6b13d68f9264202310). Inspected the README, LICENSE and `decision_models_pipeline/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
