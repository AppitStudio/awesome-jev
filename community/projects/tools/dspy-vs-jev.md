# DSPy vs Jev by Rhys Lindmark (Kevin Madura's DSPy email classifier, before and after GEPA, against Jev on the same held-out emails)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Experiment repo behind the write-up at ai.rhyslindmark.com/dspy. It runs the facility-support email classifier from Kevin Madura's "DSPy is All You Need" workshop zero-shot and after GEPA optimisation, and TypeSafe's Jev with 12 typed questions in one request, on the same 68 held-out emails and the same metric. Further lanes add learned thresholds, rewritten questions, Jev through DSPy's Choice/Noul outputs, DSPy's ReAnchor calibration and the SideQuestions optimizer. Per-email predictions and summaries are committed in `results/`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Rhys-Lindmark/dspy-vs-jev) |
| Maintainer | [Rhys Lindmark](https://github.com/Rhys-Lindmark). Independently curated. |
| Format | Python experiment scripts (uv) + results |
| Requirements | Python 3.12 and uv; a TypeSafe API key; an OpenRouter key for the DSPy lanes. |
| License | [MIT](https://github.com/Rhys-Lindmark/dspy-vs-jev/blob/e14d100273dc35f07a6601a99620c08c28be16a2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`run_jev.py`](https://github.com/Rhys-Lindmark/dspy-vs-jev/blob/e14d100273dc35f07a6601a99620c08c28be16a2/run_jev.py) at the pinned commit. |

## When to use

- Teams deciding between an optimised LLM program and typed Jev questions for a classification task.
- Mismatch: a general benchmark; it is one 68-email test set from one workshop.

## How it works

`run_jev.py` sends the questions in `questions.py` to Jev with `AsyncTypeSafeClient` from `typesafe-sdk`; `tune_jev.py` learns thresholds offline; `run_side_questions.py` and `run_reanchor.py` call `typesafe:jev-1.14.0` through DSPy. Integration evidence: [`run_jev.py`](https://github.com/Rhys-Lindmark/dspy-vs-jev/blob/e14d100273dc35f07a6601a99620c08c28be16a2/run_jev.py).

## Get started

Copy the env file, add keys and run the Jev lane.

```sh
git clone https://github.com/Rhys-Lindmark/dspy-vs-jev && cd dspy-vs-jev
cp .env.example .env   # TYPESAFE_API_KEY, OPENROUTER_API_KEY
uv sync
uv run python run_jev.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Write-up: [ai.rhyslindmark.com/dspy/](https://ai.rhyslindmark.com/dspy/)
- Side-questions page: [ai.rhyslindmark.com/dspy/side-questions/](https://ai.rhyslindmark.com/dspy/side-questions/)

## Limits and data handling

Email text goes to TypeSafe and, for the DSPy lanes, to DeepSeek through OpenRouter. Results are the author's own runs on a small set; cost figures in the README are estimates.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit e14d100273dc](https://github.com/Rhys-Lindmark/dspy-vs-jev/tree/e14d100273dc35f07a6601a99620c08c28be16a2). Inspected the README, LICENSE and `run_jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
