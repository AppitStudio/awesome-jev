# Jev + BigQuery + Cloud Run by Jeff Nelson (classify support tickets in SQL through a BigQuery remote function that calls Jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Google Cloud reference project that scores 30 fictional support tickets by owning team, urgency and whether a workflow is blocked. A private Cloud Run adapter calls Jev, and a BigQuery remote function saves the typed answers (team, route confidence, urgency and blocking probabilities, model and rubric version) so ordinary SQL can query them. Closed tickets also get a resolution-support score. A multimodal follow-up classifies photos, audio, PDFs and video in Cloud Storage with Jev 1.14 and Google's Decisions API side by side.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jeffonelson/jev-bigquery-cloudrun) |
| Maintainer | [Jeff Nelson (jeffonelson)](https://github.com/jeffonelson). Independently curated. |
| Format | Python Cloud Run adapter + BigQuery SQL |
| Requirements | A Google Cloud project with billing, `gcloud` and `bq`; a TypeSafe API key. Tests run offline on Python 3.12. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`support.py`](https://github.com/jeffonelson/jev-bigquery-cloudrun/blob/d0bc5427970c3b6a18b0eab3d612ea0794c12fec/support.py) at the pinned commit. |

## When to use

- Data teams that want Jev classifications as columns they can join and filter in BigQuery.
- Mismatch: if you are not on Google Cloud; the adapter and remote function are GCP-specific.

## How it works

`support.py` holds the category definitions and question wording and posts each ticket batch to `https://api.typesafe.ai/v1/systemone` (`JEV_MODEL`, default `jev-latest`); the adapter validates inputs and outputs, splits oversized batches and returns one JSON result per ticket to the remote function in `sql/02_create_functions.sql`. Integration evidence: [`support.py`](https://github.com/jeffonelson/jev-bigquery-cloudrun/blob/d0bc5427970c3b6a18b0eab3d612ea0794c12fec/support.py).

## Get started

Follow the setup guide to deploy the adapter and register the remote function, then score the tickets once and query the saved results.

```sh
git clone https://github.com/jeffonelson/jev-bigquery-cloudrun && cd jev-bigquery-cloudrun
# deploy the adapter and register the function: see docs/setup.md
export PROJECT_ID='YOUR_PROJECT_ID'
bq query --project_id="$PROJECT_ID" --location=US --use_legacy_sql=false --use_cache=false < sql/03_score_tickets.sql
bq query --project_id="$PROJECT_ID" --location=US --use_legacy_sql=false < sql/04_examples.sql
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Setup guide: [github.com/jeffonelson/jev-bigquery-cloudrun/blob/main/docs/setup.md](https://github.com/jeffonelson/jev-bigquery-cloudrun/blob/main/docs/setup.md)
- Multimodal starter: [github.com/jeffonelson/jev-bigquery-cloudrun/tree/main/multimodal](https://github.com/jeffonelson/jev-bigquery-cloudrun/tree/main/multimodal)

## Limits and data handling

Ticket text goes from BigQuery through your Cloud Run adapter to TypeSafe; the adapter's logs omit ticket text and keys. The 0.80 cutoffs in the example queries are illustrative, not validated thresholds. BigQuery and Cloud Run charges apply on top of Jev usage. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit d0bc5427970c](https://github.com/jeffonelson/jev-bigquery-cloudrun/tree/d0bc5427970c3b6a18b0eab3d612ea0794c12fec). Inspected the README, licence status (no licence file) and `support.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
