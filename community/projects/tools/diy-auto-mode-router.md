# DIY Auto mode by David Graça (a benchmark of whether cheap routers, including Jev, pick the right model tier for coding requests)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Two rounds of one test: given 67 one-line coding requests, can something cheap and fast pick the cheap, mid or frontier model tier? The November round compares Jev, open-weight and local routers with and without two policy rules; the December round adds other decision models and frontier models advising on their own tier. In the December table Jev 1.14 with the rules agreed with the author's labels on 74.6% of 201 decisions at $0.0243 per 1,000 and 194 ms median latency, while Gemini Decision 1 scored 89.6%. Raw responses, scoring code and charts are included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dmgrok/llm-auto-mode-router) |
| Maintainer | [David Graça](https://github.com/dmgrok) ([Before the Board](https://beforetheboard.substack.com)). Independently curated. |
| Format | Python benchmark scripts + raw results |
| Requirements | Python 3 with the listed requirements and an OpenRouter API key (Jev is called as `typesafe/jev-1.14`); local routers need their own model downloads. |
| License | [MIT](https://github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`run_jev.py`](https://github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/run_jev.py) at the pinned commit. |

## When to use

- Teams deciding whether a decision model can route coding requests to cheaper models.
- Mismatch: general model-quality benchmarks; agreement here means agreement with one author's tier labels.

## How it works

`run_jev.py` and `run_jev_v3.py` post each request to OpenRouter's System One endpoint with model `typesafe/jev-1.14` and a tier `choice` question; `results_2026-12/run_decisions.py` runs the same prompts through OpenRouter's Decisions API for every decision model, and `score.py` compares the picks with the labels. Integration evidence: [`run_jev.py`](https://github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/run_jev.py).

## Get started

Install the requirements, set your OpenRouter key and rerun any setup; raw outputs land in `raw/*.jsonl`.

```sh
git clone https://github.com/dmgrok/llm-auto-mode-router.git && cd llm-auto-mode-router
python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
export OPENROUTER_API_KEY=...
python results_2026-12/run_decisions.py typesafe/jev-1.14 jev114 3
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- December summary: [github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/results_2026-12/summary_decision_models.json](https://github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/results_2026-12/summary_decision_models.json)
- Design notes: [github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/DESIGN.md](https://github.com/dmgrok/llm-auto-mode-router/blob/245cefe44f36236e42a12e6c95cbec8e26fb5e44/DESIGN.md)

## Limits and data handling

The labels are the author's own, on 67 short prompts; the README stresses that a good score means label agreement, not task success. Jev's December figure is a rerun with two policy rules.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 245cefe44f36](https://github.com/dmgrok/llm-auto-mode-router/tree/245cefe44f36236e42a12e6c95cbec8e26fb5e44). Inspected the README, LICENSE and `run_jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
