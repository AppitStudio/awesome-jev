# LLM Triage Arena by Noor Nashef (five ways to route the same message — rules, local Qwen, hosted Gemini, Jev and Mercury — compared on accuracy, speed and cost)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A terminal app for a fictional spaceport that routes each station message to docking, cargo, medical or security with a priority and flags vague messages, using hand-written rules, a local Qwen model through Ollama, Gemini Flash-Lite on OpenRouter, Jev, or Mercury's decision model, with Redis caching. On its 24 eval messages Jev was fastest and got every department right but over-flagged messages as needing clarification.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/noornashef/llm-triage-arena) |
| Maintainer | [Noor Nashef (noornashef)](https://github.com/noornashef). Independently curated. |
| Format | Python terminal app |
| Requirements | Python with uv, an OpenRouter key; Ollama and Redis for the local and caching paths. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision_model_tester.py`](https://github.com/noornashef/llm-triage-arena/blob/edf83ce3057f2d27c546e0feed48662d59f0f623/decision_model_tester.py) at the pinned commit. |

## When to use

- Learners comparing rules, local, hosted and decision models on one routing task.
- Mismatch: statistically strong results; the eval set is 24 messages.

## How it works

`decision_model_tester.py` sends each message to `typesafe/jev-1.14` through OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with typed department, priority and clarification questions. Integration evidence: [`decision_model_tester.py`](https://github.com/noornashef/llm-triage-arena/blob/edf83ce3057f2d27c546e0feed48662d59f0f623/decision_model_tester.py).

## Get started

Sync, add keys, start Redis and run the console.

```sh
git clone https://github.com/noornashef/llm-triage-arena && cd llm-triage-arena
uv sync
cp .env.example .env   # OPENROUTER_API_KEY
uv run --env-file .env python main.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Effort comparison output: [github.com/noornashef/llm-triage-arena/blob/edf83ce3057f2d27c546e0feed48662d59f0f623/effort_comparison_output.txt](https://github.com/noornashef/llm-triage-arena/blob/edf83ce3057f2d27c546e0feed48662d59f0f623/effort_comparison_output.txt)

## Limits and data handling

Messages go to OpenRouter. Results are the author's own on a tiny eval set. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit edf83ce3057f](https://github.com/noornashef/llm-triage-arena/tree/edf83ce3057f2d27c546e0feed48662d59f0f623). Inspected the README, licence status (no licence file) and `decision_model_tester.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
