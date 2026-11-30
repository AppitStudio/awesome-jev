# trading-jev by mario (momentum screen for Indonesian IDX small caps where Jev decides ENTER or SKIP and a journal scores whether it was right; places no orders)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Standard-library Python screen for the IDX "gorengan" price band: Python fetches IDX and Yahoo Finance data and computes 23 categories, Jev scores the shortlist and decides ENTER or SKIP, and every decision is journalled in SQLite so you can check later whether the model earned its place. A local web UI shows the scan, the journal and calibration. No orders are placed; a human presses buy. Not financial advice; the design record (`MASTER_PLAN.md`) lists the author's measurements.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mariobgsp/trading-jev) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/mariobgsp/trading-jev#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build run on your own machine; you supply the decision-model key (the author used `jev-1.13-free`). Checked 2026-11-30. |
| Jev evidence | [`decider.py`](https://github.com/mariobgsp/trading-jev/blob/dfed2e9aabb496a60376577e2a99af60f357a888/decider.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [mario (mariobgsp)](https://github.com/mariobgsp). Independently curated. |
| Format | Python 3.9+ (standard library only) with a local web UI |
| Platform and availability | Local Python app with a browser UI on 127.0.0.1. |
| Jev's role | Jev makes the ENTER/SKIP call on each shortlisted stock; code computes the indicators and keeps the journal. |
| Requirements | Python 3.9+; the author's separate `trading-tools` repo checked out beside it; a decision-model key and endpoint in `.env`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Traders researching whether a decision model adds value to a rules-based screen, with every call recorded.
- Mismatch: automated trading; it never places orders.

## How it works

`decider.py` posts the shortlist to the configured structured endpoint (`JEV_API_URL`, `JEV_MODEL`) and validates the typed answer; a chat-model backend is an alternative. Integration evidence: [`decider.py`](https://github.com/mariobgsp/trading-jev/blob/dfed2e9aabb496a60376577e2a99af60f357a888/decider.py).

## Get started

Copy `.env.example`, add the key and endpoint, run the self-checks, then start the UI.

```sh
git clone https://github.com/mariobgsp/trading-jev && cd trading-jev
cp .env.example .env   # JEV_API_KEY / JEV_API_URL / JEV_MODEL
python3 decider.py demo
python3 serve.py       # http://127.0.0.1:8787
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Design record: [github.com/mariobgsp/trading-jev/blob/main/MASTER_PLAN.md](https://github.com/mariobgsp/trading-jev/blob/main/MASTER_PLAN.md)

## Limits and data handling

Market data comes from IDX and Yahoo Finance; candidate data goes to the decision endpoint. Needs a second repo by the same author. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit dfed2e9aabb4](https://github.com/mariobgsp/trading-jev/tree/dfed2e9aabb496a60376577e2a99af60f357a888). Inspected the README, licence status (no licence file) and `decider.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
