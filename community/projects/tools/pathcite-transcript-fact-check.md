# PathCite by Ashwin Sayenju (a research tool that fact-checks the medical claims in a doctor's consultation transcript, with Jev triaging each sentence)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A research-use web app that reviews a diarized consultation transcript. Jev sorts each doctor sentence into small talk, a medical claim or a likely transcription error; an OpenAI model suggests fixes for errors and writes searches; hybrid search (BM25 plus pgvector) pulls passages from 9,543 NICE, PubMed and WikiDoc chunks; and Jev gives one confidence for each verdict (accurate, inaccurate, incomplete, not verified or sources disagree), shown on review cards with supporting and contradicting sources. It also includes a ResNet-18 colorectal H&E tissue classifier. Not a medical device.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/asayenju/PathCite-AI-Pathology-Assistant) |
| Maintainer | [Ashwin Sayenju](https://github.com/asayenju). Independently curated. |
| Format | FastAPI backend (Docker) + Vite frontend + offline corpus pipeline (Postgres + pgvector) |
| Requirements | Python 3 and Node.js; a Postgres database with pgvector and the ingested corpus; your own TypeSafe and OpenAI API keys. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/ash_ships/status/2127541733089067158)). |
| Jev evidence | [`backend/app/triage/jev.py`](https://github.com/asayenju/PathCite-AI-Pathology-Assistant/blob/246cc727b778de52f8fc52dda0ed2f078b63574b/backend/app/triage/jev.py) at the pinned commit. |

## When to use

- Builders studying how to combine a decision model with retrieval to verify claims and say "not verified" instead of guessing.
- Mismatch: clinical use; the maintainer states research use only, not a medical device, and the bundled conversations are synthetic.

## How it works

`backend/app/triage/jev.py` is a thin async client for `POST /v1/systemone` on `https://api.typesafe.ai` (pinned `jev-1.14.0` in `backend/app/config.py`); the triage router asks Jev to label each sentence span and the checker asks it for a final confidence on the gathered evidence. Integration evidence: [`backend/app/triage/jev.py`](https://github.com/asayenju/PathCite-AI-Pathology-Assistant/blob/246cc727b778de52f8fc52dda0ed2f078b63574b/backend/app/triage/jev.py).

## Get started

Run the backend and frontend locally, after configuring keys and the evidence database (see `.env.example`).

```sh
git clone https://github.com/asayenju/PathCite-AI-Pathology-Assistant.git && cd PathCite-AI-Pathology-Assistant
cd backend && python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && uvicorn app.main:app --reload
# second terminal: cd frontend && npm install && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Launch thread with demo video: [x.com/ash_ships/status/2127541733089067158](https://x.com/ash_ships/status/2127541733089067158)
- Jev triage design: [github.com/asayenju/PathCite-AI-Pathology-Assistant/blob/246cc727b778de52f8fc52dda0ed2f078b63574b/docs/PRD-jev-triage.md](https://github.com/asayenju/PathCite-AI-Pathology-Assistant/blob/246cc727b778de52f8fc52dda0ed2f078b63574b/docs/PRD-jev-triage.md)
- Evals: [github.com/asayenju/PathCite-AI-Pathology-Assistant#evals](https://github.com/asayenju/PathCite-AI-Pathology-Assistant#evals)

## Limits and data handling

Doctor-turn text goes to TypeSafe and OpenAI; the README says images and transcripts are processed in memory and not stored or logged. The evidence corpus covers about 1,000 papers, so many claims come back not verified. The tissue classifier's score is uncalibrated and drops sharply on other datasets. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 246cc727b778](https://github.com/asayenju/PathCite-AI-Pathology-Assistant/tree/246cc727b778de52f8fc52dda0ed2f078b63574b). Inspected the README, licence status (no licence file) and `backend/app/triage/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
