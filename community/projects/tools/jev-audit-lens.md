# Jev Audit Lens by chitrakumarsai (one plain LLM prompt against Jev plus code on three synthetic audit tasks)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Demo app for teams and stakeholders that runs the same synthetic audit tasks two ways: one prompt to an OpenAI model that reads, extracts, calculates and judges, and a pipeline where code finds the values and does the arithmetic while Jev makes small typed judgments and sends low-confidence items to a review lane. The three scenarios are invoice reconciliation, a clause-risk review and a citation check, scored against hand-written answer keys; a Replay mode plays recorded live runs at no cost.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chitrakumarsai/jev-tutorial) |
| Maintainer | [chitrakumarsai](https://github.com/chitrakumarsai). Independently curated. |
| Format | Python (FastAPI) backend + web UI |
| Requirements | Python 3.11 and uv; Node.js 22.14; TypeSafe and OpenAI keys only for Live mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/providers/jev/live.py`](https://github.com/chitrakumarsai/jev-tutorial/blob/d3ee0d2065c831bea834de6b9e36fce9c10cdc3a/src/jev/providers/jev/live.py) at the pinned commit. |

## When to use

- Teams explaining to stakeholders where a decision model plus code beats one big LLM prompt on document checks.
- Mismatch: real audit work; the data is synthetic.

## How it works

`src/jev/providers/jev/live.py` sends each item's Choice, Score or Noul question through the official `typesafe_sdk` (`AsyncTypeSafeClient`); recorded responses drive the Replay mode, and a spend ledger guards Live runs. Integration evidence: [`src/jev/providers/jev/live.py`](https://github.com/chitrakumarsai/jev-tutorial/blob/d3ee0d2065c831bea834de6b9e36fce9c10cdc3a/src/jev/providers/jev/live.py).

## Get started

Sync the backend, install the web UI and start both; the app opens in Replay mode.

```sh
git clone https://github.com/chitrakumarsai/jev-tutorial && cd jev-tutorial
cp .env.example .env   # keys only for Live mode
uv sync && npm --prefix web ci
uv run uvicorn jev.api.app:create_app --factory --port 8000
npm --prefix web run dev   # http://localhost:5173
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Run of show: [github.com/chitrakumarsai/jev-tutorial/blob/main/docs/RUN-OF-SHOW.md](https://github.com/chitrakumarsai/jev-tutorial/blob/main/docs/RUN-OF-SHOW.md)

## Limits and data handling

Live mode sends synthetic documents to TypeSafe and OpenAI. Results are the author's recorded runs on fictional data. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit d3ee0d2065c8](https://github.com/chitrakumarsai/jev-tutorial/tree/d3ee0d2065c831bea834de6b9e36fce9c10cdc3a). Inspected the README, licence status (no licence file) and `src/jev/providers/jev/live.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
