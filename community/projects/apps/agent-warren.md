# Agent Warren by AmishKakka (a multi-agent stock research app where Jev decides which research agents and data calls each question needs before Gemini writes the note)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A LangGraph web app that turns a question, with an optional NASDAQ ticker, into an investment research note. Jev acts as the supervisor: it scores whether the question needs news, financial statements, analyst outlook or sector agents, and only those above the threshold run in parallel. The statement and outlook agents ask Jev again which yfinance calls to make, and SEC EDGAR figures are pulled when a specific quarter is named. Gemini writes the final note from the evidence, and a side panel shows the supervisor scores and raw tool responses.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AmishKakka/finance-agent) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://finance-agent-uno-f70a.vercel.app) |
| Pricing and access | Hosted demo loads without an account (HTTP 200, checked 2026-12-07). Self-hosting needs your own Gemini, TypeSafe and Tavily keys (free tiers per the README). |
| Jev evidence | [`agents.py`](https://github.com/AmishKakka/finance-agent/blob/6671b0da8add373814361007af1a617707af049a/agents.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [AmishKakka](https://github.com/AmishKakka). Independently curated. |
| Format | Python FastAPI + LangGraph web app |
| Platform and availability | Web app (FastAPI, deployed on Vercel); also runs locally with uvicorn. |
| Jev's role | Scores each research agent with a yes/no question (run at 0.53 or above) and, inside agents, picks which data calls to make (run at 0.65 or above). |
| Requirements | A modern browser for the hosted demo; Python plus Gemini, TypeSafe and Tavily API keys to self-host. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Developers looking for a worked example of a decision model routing work between LangGraph agents.
- Mismatch: investment decisions; notes are generated from public data and are not financial advice.

## How it works

`agents.py` builds a `TypeSafeClassifier` from `langchain-typesafe` and asks `Noul` questions such as `need_news`, `need_fin_stmt` and `need_outlook`; agents above the threshold run, and the controller passes their evidence to Gemini. Integration evidence: [`agents.py`](https://github.com/AmishKakka/finance-agent/blob/6671b0da8add373814361007af1a617707af049a/agents.py).

## Get started

Try the hosted demo, or clone it, add your keys to `.env` and run it with uvicorn.

```sh
git clone https://github.com/AmishKakka/finance-agent.git && cd finance-agent
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# .env: GEMINI_API_KEY=... JEV_API_KEY=... TAVILY_API_KEY=...
python setup_data.py
uvicorn main:app --reload
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted demo: [finance-agent-uno-f70a.vercel.app](https://finance-agent-uno-f70a.vercel.app)
- SEC EDGAR helper: [github.com/AmishKakka/finance-agent/blob/6671b0da8add373814361007af1a617707af049a/sec_edgar.py](https://github.com/AmishKakka/finance-agent/blob/6671b0da8add373814361007af1a617707af049a/sec_edgar.py)

## Limits and data handling

Questions go to TypeSafe, Gemini and Tavily. Generated notes can be wrong or incomplete. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 6671b0da8add](https://github.com/AmishKakka/finance-agent/tree/6671b0da8add373814361007af1a617707af049a). Inspected the README, the repository root (no licence file) and `agents.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
