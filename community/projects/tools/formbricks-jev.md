# Formbricks Jev webhook by gbesse (signed Formbricks Hub webhook receiver that records an idempotent Jev decision per feedback record)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A small Python service that receives signed Formbricks Hub `feedback_record.created` and `.updated` webhooks, asks Jev your configured question about the feedback, and stores the decision in SQLite keyed by webhook id, so retries never produce a second decision. A failed Jev call returns 503 so Hub retries.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/formbricks-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python webhook service (Dockerfile included) |
| Requirements | Python 3 with `requirements.txt`; `FORMBRICKS_WEBHOOK_SECRET`, `JEV_QUESTION`, `JEV_API_KEY`; TLS terminated by a reverse proxy. |
| License | [MIT](https://github.com/gbesse/formbricks-jev/blob/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`formbricks_jev.py`](https://github.com/gbesse/formbricks-jev/blob/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed/formbricks_jev.py) at the pinned commit. |

## When to use

- Teams collecting feedback in Formbricks who want each response tagged by Jev (for example, needs follow-up or not) without changing their surveys.
- Mismatch: dashboards or reporting; it only stores decisions in a local SQLite file.

## How it works

`formbricks_jev.py` verifies the webhook signature and calls `jev_common.py`, which posts the feedback text and question to TypeSafe's System One API (`jev-1.13.0`); results go to `decisions.sqlite3`. Integration evidence: [`formbricks_jev.py`](https://github.com/gbesse/formbricks-jev/blob/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed/formbricks_jev.py).

## Get started

Install the requirements, set the three variables, start the server and register the webhook in Formbricks Hub.

```sh
git clone https://github.com/gbesse/formbricks-jev.git
cd formbricks-jev && pip install -r requirements.txt
export FORMBRICKS_WEBHOOK_SECRET=... JEV_QUESTION="..." JEV_API_KEY=...
python formbricks_jev.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dockerfile: [github.com/gbesse/formbricks-jev/blob/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed/Dockerfile](https://github.com/gbesse/formbricks-jev/blob/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed/Dockerfile)

## Limits and data handling

Feedback text goes to TypeSafe. Community example.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit f0f66e6bf023](https://github.com/gbesse/formbricks-jev/tree/f0f66e6bf023b7b616badf33450c5dfe30a2e2ed). Inspected the README, LICENSE status and `formbricks_jev.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
