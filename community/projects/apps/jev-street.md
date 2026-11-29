# Jev-Street by Aum Ghag (swarm of 12 analyst agents answering typed questions with Jev to forecast a stock one quarter ahead)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Research web app that forecasts where a stock's price will be one quarter ahead and shows its work: 12 analyst agents each read a different slice of a point-in-time company dossier and answer typed, checkable questions with Jev (for example "will EPS beat by more than 5%?"); code pools the answers and runs a valuation Monte Carlo into a price distribution, and every forecast goes into a hashed ledger that is scored against reality. Demo mode uses 12 synthetic companies and an offline simulator. It does not trade and its report avoids buy or sell advice; not financial advice.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/agcodester/JEV-Street) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/agcodester/JEV-Street#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; demo mode runs offline with no keys, live mode needs a TypeSafe key. Checked 2026-11-29. |
| Jev evidence | [`backend/app/jev/client.py`](https://github.com/agcodester/JEV-Street/blob/5cbef6b48f62ad9aa405057acb60d58edba27dba/backend/app/jev/client.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Aum Ghag](https://github.com/agcodester). Independently curated. |
| Format | Python (FastAPI) + TypeScript (React) web app |
| Platform and availability | Local web app (FastAPI backend + Vite frontend). |
| Jev's role | Jev answers each agent's typed questions; code pools them into a price distribution. |
| Requirements | Python 3.11+ and Node 20+; a TypeSafe API key for live mode (demo mode needs none). |
| License | [MIT](https://github.com/agcodester/JEV-Street/blob/5cbef6b48f62ad9aa405057acb60d58edba27dba/LICENSE) |

## When to use

- Developers exploring multi-agent forecasting with typed answers and a scored ledger.
- Mismatch: investment advice or trading; it places no orders and is not financial advice.

## How it works

`backend/app/jev/client.py` posts each agent's dossier slice and questions to `{JEV_BASE_URL}/v1/systemone` (default `https://api.typesafe.ai`, `jev-latest`) when `JEV_MODE=live`; demo mode swaps in a local simulator. Integration evidence: [`backend/app/jev/client.py`](https://github.com/agcodester/JEV-Street/blob/5cbef6b48f62ad9aa405057acb60d58edba27dba/backend/app/jev/client.py).

## Get started

Copy the env file (demo mode works with no keys), start the backend and the frontend.

```sh
git clone https://github.com/agcodester/JEV-Street && cd JEV-Street && cp .env.example .env
cd backend && python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && uvicorn app.main:app --port 8000
# second terminal: cd frontend && npm install && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo vs live mode: [github.com/agcodester/JEV-Street#demo-vs-live-mode](https://github.com/agcodester/JEV-Street#demo-vs-live-mode)

## Limits and data handling

Live mode sends company dossiers (public market data) to TypeSafe. Forecasts are experimental.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 5cbef6b48f62](https://github.com/agcodester/JEV-Street/tree/5cbef6b48f62ad9aa405057acb60d58edba27dba). Inspected the README, LICENSE and `backend/app/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
