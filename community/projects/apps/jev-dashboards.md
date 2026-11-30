# Jev Dashboards by Sukriti Sehgal (turns a messy CSV or Google Sheet into a live dashboard; Jev decides what each column means, code does the maths)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted web app: connect a CSV, JSON export or Google Sheet and get a live dashboard in seconds. Jev answers typed questions once per column (type, role, cents or not, filter) and once per table for units, a question is shown to the user when a unit decision is unsure (0.2 to 0.8), and tested code parses dates, money formats and booleans and does every aggregation. A Decision Inspector shows each decision with its probability. Includes an evaluation harness comparing rules, gradient boosting, LLMs and decision models, with the author's single-run results on a mostly synthetic set presented as learning notes, not a benchmark.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sukritisehgal-28/jev-dashboards) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/sukritisehgal-28/jev-dashboards#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (self-hosted FastAPI + Next.js); live mode needs your TypeSafe key with a default $1.00 spend cap, and `JEV_MOCK=1` runs offline for free. Checked 2026-11-30. |
| Jev evidence | [`app/backend/jevdash/jev.py`](https://github.com/sukritisehgal-28/jev-dashboards/blob/8ffe9974707dbfbb3e6d7dca2ea679d3dbf126b3/app/backend/jevdash/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Sukriti Sehgal](https://github.com/sukritisehgal-28). Independently curated. |
| Format | Python (FastAPI) + TypeScript (Next.js) web app |
| Platform and availability | Self-hosted web app (FastAPI backend + Next.js 15 frontend), run locally. |
| Jev's role | Jev types each column and its units; code parses and computes everything. |
| Requirements | Python 3.13, Node.js; a TypeSafe API key for live mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Founders and analysts turning Stripe, Shopify or KPI exports into dashboards without hand-typing every column.
- Mismatch: a hosted BI product; it is a local, self-run project.

## How it works

`app/backend/jevdash/jev.py` posts column and table questions to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0`, caches decisions per dataset and stops at `JEV_BUDGET_USD`. Integration evidence: [`app/backend/jevdash/jev.py`](https://github.com/sukritisehgal-28/jev-dashboards/blob/8ffe9974707dbfbb3e6d7dca2ea679d3dbf126b3/app/backend/jevdash/jev.py).

## Get started

Start the backend with your key (or `JEV_MOCK=1`), then the frontend.

```sh
git clone https://github.com/sukritisehgal-28/jev-dashboards.git && cd jev-dashboards/app/backend
python3 -m venv .venv && .venv/bin/pip install -e ../../eval -e ".[dev]"
echo "TYPESAFE_API_KEY=your-key" > .env && .venv/bin/uvicorn jevdash.api:app --port 8000
cd ../web && npm install && npm run dev   # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dashboard screenshot: [github.com/sukritisehgal-28/jev-dashboards/blob/main/docs/images/dashboard.png](https://github.com/sukritisehgal-28/jev-dashboards/blob/main/docs/images/dashboard.png)

## Limits and data handling

Column headers and sample rows are sent to TypeSafe in live mode; the spend cap is the app's own estimate, not a provider limit. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 8ffe9974707d](https://github.com/sukritisehgal-28/jev-dashboards/tree/8ffe9974707dbfbb3e6d7dca2ea679d3dbf126b3). Inspected the README, licence status (no licence file) and `app/backend/jevdash/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
