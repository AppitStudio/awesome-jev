# Jev Kafka Connect DLQ Triage by gbesse (groups dead-letter-queue records and classifies the likely failure family)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Groups Kafka Connect dead letter queue records by connector, stage and exception class, then asks Jev for the likely failure family of each group: `schema`, `transient`, `permission` or `review`. Only error headers and runbook context are sent, never record values, keys or exception messages, and nothing is replayed automatically.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-dlq-triage) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python CLI |
| Requirements | Python 3 with `requirements.txt`, `TYPESAFE_API_KEY`, and a JSON export of DLQ records with Kafka Connect context headers enabled. |
| License | [MIT](https://github.com/gbesse/jev-dlq-triage/blob/01400ab1dc6f3457517abfab5d5268f4af347210/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/gbesse/jev-dlq-triage/blob/01400ab1dc6f3457517abfab5d5268f4af347210/jev.py) at the pinned commit. |

## When to use

- Data teams triaging a noisy DLQ who want failures grouped and labeled before deciding what to replay.
- Mismatch: direct broker integration; this release reads exported JSON only.

## How it works

`jev.py` posts one request per group to TypeSafe's System One API (`jev-1.13.0`); `review_core.py` builds the groups (up to 500 records and five groups per batch). Integration evidence: [`jev.py`](https://github.com/gbesse/jev-dlq-triage/blob/01400ab1dc6f3457517abfab5d5268f4af347210/jev.py).

## Get started

Run the demo, then a batch exported from your DLQ consumer.

```sh
python3 -m pip install -r requirements.txt
python3 app.py --demo
python3 app.py --input path/to/batch.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example batch: [github.com/gbesse/jev-dlq-triage/blob/01400ab1dc6f3457517abfab5d5268f4af347210/examples/case.json](https://github.com/gbesse/jev-dlq-triage/blob/01400ab1dc6f3457517abfab5d5268f4af347210/examples/case.json)

## Limits and data handling

Connector names, stages, exception class names, sample positions and your runbook context go to TypeSafe; payloads stay local.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 01400ab1dc6f](https://github.com/gbesse/jev-dlq-triage/tree/01400ab1dc6f3457517abfab5d5268f4af347210). Inspected the README, LICENSE and `jev.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
