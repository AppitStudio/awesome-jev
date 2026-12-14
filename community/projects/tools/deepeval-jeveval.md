# JevEval in DeepEval by Confident AI (LLM evaluation metric where Jev answers your weighted yes/no, score and choice questions instead of an LLM judge)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A custom metric in the DeepEval evaluation framework. You write bounded questions about a test case (Noul, Score or Choice, each with a weight); Jev answers them as calibrated probabilities and the score is their weighted mean. No LLM writes the verdict: even the reason text is built in code from Jev's answers, so the same case gets the same reason. ConversationalJevEval scores whole conversations the same way.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/confident-ai/deepeval) |
| Maintainer | [Confident AI](https://github.com/confident-ai). Independently curated. |
| Format | Python and TypeScript library metric (`deepeval` on PyPI) |
| Requirements | Python with `deepeval` and `typesafe-sdk` installed, and `TYPESAFE_API_KEY`. JevEval has no LLM fallback; it errors if Jev is not configured. |
| License | [Apache-2.0](https://github.com/confident-ai/deepeval/blob/3c4c77eb4f368eb09d3128e54d494625622842d7/LICENSE.md) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/SCR01111/status/2132534868525584429)). |
| Jev evidence | [`deepeval/metrics/jev_eval/jev_eval.py`](https://github.com/confident-ai/deepeval/blob/3c4c77eb4f368eb09d3128e54d494625622842d7/deepeval/metrics/jev_eval/jev_eval.py) at the pinned commit. |

## When to use

- Teams that already use DeepEval (or want pytest-style LLM tests) and need custom metrics that score the same way every run, with each number traceable to a question they wrote.
- Mismatch: open-ended criteria you have not broken into questions; DeepEval points to its LLM-written GEval for that.

## How it works

`JevEval` builds a state from the test-case fields you list in `evaluation_params`, sends all your questions to Jev in one request through DeepEval's `TypeSafeModel` (default `jev-latest`), and combines the returned probabilities into a weighted mean; Choice options with credit `None` let a question drop out when it does not apply. Integration evidence: [`deepeval/metrics/jev_eval/jev_eval.py`](https://github.com/confident-ai/deepeval/blob/3c4c77eb4f368eb09d3128e54d494625622842d7/deepeval/metrics/jev_eval/jev_eval.py).

## Get started

Install DeepEval and TypeSafe's SDK, set your key, then define a metric with your questions (see the official docs page for full examples).

```sh
pip install -U deepeval typesafe-sdk
export TYPESAFE_API_KEY=...
# from deepeval.metrics import JevEval
# from deepeval.metrics.jev_eval import Noul, Score, Choice
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Official docs: [deepeval.com/docs/metrics-jev-eval](https://deepeval.com/docs/metrics-jev-eval)
- Ready-made question sets: [deepeval.com/docs/guides-jev-eval-examples](https://deepeval.com/docs/guides-jev-eval-examples)
- Conversational version: [github.com/confident-ai/deepeval/blob/3c4c77eb4f368eb09d3128e54d494625622842d7/deepeval/metrics/conversational_jev_eval/conversational_jev_eval.py](https://github.com/confident-ai/deepeval/blob/3c4c77eb4f368eb09d3128e54d494625622842d7/deepeval/metrics/conversational_jev_eval/conversational_jev_eval.py)

## Limits and data handling

Each evaluation sends the listed test-case fields (inputs, outputs, tool calls, conversation turns) to TypeSafe. Scores depend on the questions and weights you write; DeepEval's docs and launch claims are vendor statements and were not reproduced here. DeepEval as a whole supports many LLM providers; this listing covers only the Jev-based metric.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 3c4c77eb4f36](https://github.com/confident-ai/deepeval/tree/3c4c77eb4f368eb09d3128e54d494625622842d7). Inspected the README, LICENSE status and `deepeval/metrics/jev_eval/jev_eval.py` at the pinned commit; nothing was installed or run on the review host. Also read the official JevEval docs page. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
