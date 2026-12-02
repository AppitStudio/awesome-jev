# Revenue Forecast with Jev by Orcaset (bottoms-up revenue model where Jev decides each contract's renewal from client history and CRM notes)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Example financial model built on the Orcaset Python library: a bottoms-up revenue forecast for 1,000 simulated clients. At each contract roll date Jev decides whether the client renews, picks the change in annual contract value from bucketed choices (non-renewal, down 10%, flat, up 25% and so on) and, for non-renewals, the likely termination reason. Forecasts are lazy Orcaset series, so Jev is only called when a query needs a contract, with contracts ending in the same year batched together; reports include cohort run-off and churn grouped by cause.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Orcaset/jev-revenue-forecaset) |
| Maintainer | [Orcaset](https://github.com/Orcaset). Independently curated. |
| Format | Python example project (uv) |
| Requirements | Python with uv; a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`rev_model/jev.py`](https://github.com/Orcaset/jev-revenue-forecaset/blob/35cdcf266b46a40876191144b77cce0df9dd4d29/rev_model/jev.py) at the pinned commit. |

## When to use

- Finance and FP&A developers who want to see a judgment model inside a spreadsheet-style forecast.
- Mismatch: a production forecasting tool; the client data is simulated.

## How it works

`rev_model/jev.py` uses `typesafe_sdk.AsyncTypeSafeClient` with `Choice` questions for the renewal bucket and termination reason, built from each client's contract history and CRM notes. Integration evidence: [`rev_model/jev.py`](https://github.com/Orcaset/jev-revenue-forecaset/blob/35cdcf266b46a40876191144b77cce0df9dd4d29/rev_model/jev.py).

## Get started

Sync dependencies, set your key and run the model.

```sh
git clone https://github.com/Orcaset/jev-revenue-forecaset && cd jev-revenue-forecaset
export TYPESAFE_API_KEY=...
uv sync
uv run main.py     # annual tables
uv run report.py   # revenue by cohort, churn by quarter
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video and README: [github.com/Orcaset/jev-revenue-forecaset#readme](https://github.com/Orcaset/jev-revenue-forecaset#readme)
- Orcaset library: [github.com/orcaset/orcaset-py](https://github.com/orcaset/orcaset-py)

## Limits and data handling

Simulated client histories and CRM notes go to TypeSafe. The README notes run times from about 3 to 112 seconds depending on API rate limiting. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 35cdcf266b46](https://github.com/Orcaset/jev-revenue-forecaset/tree/35cdcf266b46a40876191144b77cce0df9dd4d29). Inspected the README, licence status (no licence file) and `rev_model/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
