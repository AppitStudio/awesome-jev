# Support triage with Jev by shvinn (a Streamlit demo for a fictional food delivery app: Jev answers typed questions, Python rules act)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A small, readable support-triage system for a fictional food delivery app. For each ticket Jev answers typed questions — a `choice` for the topic (food quality, wrong or missing items, delivery, driver conduct, billing, account, app problem, feedback), `noul` checks for safety risk, legal or chargeback threats, refund requests and churn intent, and a `score` for mood — and plain Python rules (`rules.py`) decide routing and priority against the sample orders. It includes a ticket simulator, an evaluation script and a Streamlit UI, plus a `hello_jev.py` intro that compares with a local Ollama model.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shvinn/jev-support-triage) |
| Maintainer | [shvinn](https://github.com/shvinn). Independently curated. |
| Format | Python demo (Streamlit + uv) |
| Requirements | Python with uv, a TypeSafe API key (`TYPESAFE_API_KEY`); Ollama only for `hello_jev.py`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`triage.py`](https://github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/triage.py) at the pinned commit. |

## When to use

- Developers learning how to split support triage into Jev questions plus deterministic rules.
- Mismatch: production helpdesks; it is a demo on synthetic tickets.

## How it works

`triage.py` uses the `typesafe_sdk` `TypeSafeClient` pinned to `jev-1.14.0` with `Choice`, `Noul` and `Score` questions; `rules.py` and `pipeline.py` turn the answers into actions. Integration evidence: [`triage.py`](https://github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/triage.py).

## Get started

Sync dependencies, add your key to `.env`, then run the simulator, evaluation or Streamlit app.

```sh
git clone https://github.com/shvinn/jev-support-triage && cd jev-support-triage
uv sync
echo 'TYPESAFE_API_KEY=your-key' > .env
uv run --env-file .env streamlit run app.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Rules: [github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/rules.py](https://github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/rules.py)
- Evaluation: [github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/evaluate.py](https://github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/evaluate.py)
- Sample tickets: [github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/data/tickets.json](https://github.com/shvinn/jev-support-triage/blob/a237a28a7ff5836d4c9f2413c3d355cf435de36d/data/tickets.json)

## Limits and data handling

Ticket text goes to TypeSafe. Data is synthetic. No licence file on the reviewed commit, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit a237a28a7ff5](https://github.com/shvinn/jev-support-triage/tree/a237a28a7ff5836d4c9f2413c3d355cf435de36d). Inspected the README, the repository root (no licence file) and `triage.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
