# Jev job router by Raviteja Bejawada (a CLI that gates job postings: plain rules reject the obvious, Jev decides apply, skip or unsure for the rest)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

A command-line gate and ranker for job postings you have already fetched. Python rules first reject postings on location, required years, pay floor, staffing reposts, sponsorship or clearance and seniority; what remains goes to one Jev call that answers apply/skip/unsure, a 0–4 fit score and checks such as minimum years and US location. APPLY postings are ranked (with a sponsorship boost from a local USCIS lookup); UNSURE is the only verdict meant for a stronger model or a person, and every decision is logged.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Raviteja-1851/jev-job-router) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Raviteja-1851/jev-job-router#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply a TypeSafe API key and pay for Jev calls (the README estimates about $0.0002 per scored posting). Checked 2026-12-06. |
| Jev evidence | [`src/jev_router/scoring.py`](https://github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/src/jev_router/scoring.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Raviteja Bejawada](https://github.com/Raviteja-1851). Independently curated. |
| Format | Python CLI (pip install from source) |
| Platform and availability | Python CLI (`jev` / `python -m jev_router`) on your own computer; fetching postings is left to you. |
| Jev's role | Answers APPLY, SKIP or UNSURE, a fit score and several yes/no and choice checks for each posting that survives the rule-based gates. |
| Requirements | Python 3 and a TypeSafe API key (`TYPESAFE_API_KEY`); postings saved to disk by your own fetcher. |
| License | [MIT](https://github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/LICENSE) |

## When to use

- Job seekers or builders of apply pipelines who want to spend a cheap model call only on postings that pass basic rules.
- Mismatch: a job board or scraper; fetching postings stays outside this repo.

## How it works

`src/jev_router/scoring.py` calls `client.system_one(state, questions)` from the TypeSafe Python SDK on `jev-latest` (retrying once on connection errors), parses the choice, score and noul answers with their confidences, and merges them with the rule-based gates; an optional stronger model is asked again only on UNSURE. Integration evidence: [`src/jev_router/scoring.py`](https://github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/src/jev_router/scoring.py).

## Get started

Install from source, copy the example config, set your TypeSafe key and download the public USCIS data.

```sh
git clone https://github.com/Raviteja-1851/jev-job-router.git && cd jev-job-router
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp config.example.yaml config.yaml
export TYPESAFE_API_KEY=...
python -m jev_router.h1b_download
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/config.example.yaml](https://github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/config.example.yaml)
- Question schema: [github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/src/jev_router/prompts.py](https://github.com/Raviteja-1851/jev-job-router/blob/fd7f2431ef8a6685ff795fff753631c7d31822c1/src/jev_router/prompts.py)

## Limits and data handling

Posting text goes to TypeSafe with your key. Ranking penalties and boosts are the maintainer's choices, set in the config. Its companion [X Job Radar](https://github.com/Raviteja-1851/x-job-radar) uses Grok, not Jev.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit fd7f2431ef8a](https://github.com/Raviteja-1851/jev-job-router/tree/fd7f2431ef8a6685ff795fff753631c7d31822c1). Inspected the README, LICENSE and `src/jev_router/scoring.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
