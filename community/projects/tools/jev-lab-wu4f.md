# Jev Lab by wu4f (course lab app with five Jev experiments: ticket routing, review scoring, the trolley problem, LLM guardrails and email triage)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Local-first FastAPI app for exploring TypeSafe's Jev in a course lab (the repo describes it as the demo site for an "AI 112" Jev lab). Five separate experiments cover ticket routing, review scoring, the trolley problem, LLM guardrails and probability-driven email triage. Includes a Cloud Run deploy button and an optional network allow-list for classroom use.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wu4f/jev-demo) |
| Maintainer | [wu4f](https://github.com/wu4f). Independently curated. |
| Format | Python (FastAPI) web app |
| Requirements | Python 3.10+ and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`app.py`](https://github.com/wu4f/jev-demo/blob/5b515291bb877f50fa387cf491205f77210c345b/app.py) at the pinned commit. |

## When to use

- Instructors and learners wanting small hands-on Jev experiments.
- Mismatch: production use; it is teaching material.

## How it works

`app.py` uses `typesafe_sdk` (`AsyncTypeSafeClient`) with `TYPESAFE_API_KEY` and the model from `TYPESAFE_DEFAULT_MODEL` (default `jev-latest`) for each experiment. Integration evidence: [`app.py`](https://github.com/wu4f/jev-demo/blob/5b515291bb877f50fa387cf491205f77210c345b/app.py).

## Get started

Create a virtual environment, add your key to `.env` and run the app.

```sh
git clone https://github.com/wu4f/jev-demo && cd jev-demo
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
# add TYPESAFE_API_KEY to .env, then run app.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Run locally: [github.com/wu4f/jev-demo#run-locally](https://github.com/wu4f/jev-demo#run-locally)

## Limits and data handling

Inputs typed into the experiments go to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 5b515291bb87](https://github.com/wu4f/jev-demo/tree/5b515291bb877f50fa387cf491205f77210c345b). Inspected the README and `app.py` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
