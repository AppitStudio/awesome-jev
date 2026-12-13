# Zammad Jev Triage by gbesse (signed Zammad webhook service where Jev picks the team for each customer article)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A small service for Zammad help desks: it verifies the webhook's HMAC signature, asks Jev which team a new customer article belongs to, and updates the ticket's `group_id` only when an explicit mapping is configured. Uncertain cases stay for review, and internal or already-correct articles are ignored.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/zammad-jev-triage) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python webhook service |
| Requirements | Python 3, a Zammad instance with webhook and API token, and `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/gbesse/zammad-jev-triage/blob/8593209782234f727ad4a85af3723db903319d8c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_core.py`](https://github.com/gbesse/zammad-jev-triage/blob/8593209782234f727ad4a85af3723db903319d8c/jev_core.py) at the pinned commit. |

## When to use

- Help desks that want incoming tickets routed to a team automatically, with a review fallback.
- Mismatch: complex routing rules beyond a team choice, or fully hands-off triage.

## How it works

`jev_core.py` posts the article text and `policy.json` teams to TypeSafe's System One API (`jev-1.13.0`) as a choice question; `app.py` and `webhook.py` verify signatures and call the Zammad API. Integration evidence: [`jev_core.py`](https://github.com/gbesse/zammad-jev-triage/blob/8593209782234f727ad4a85af3723db903319d8c/jev_core.py).

## Get started

Set the server variables and run the service, then point a Zammad webhook and trigger at `/webhook`.

```sh
export TYPESAFE_API_KEY=... ZAMMAD_WEBHOOK_SECRET=... ZAMMAD_URL=... ZAMMAD_API_TOKEN=...
export ZAMMAD_GROUP_IDS='{"billing":2,"technical":3}'
python3 app.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Policy example: [github.com/gbesse/zammad-jev-triage/blob/8593209782234f727ad4a85af3723db903319d8c/policy.json](https://github.com/gbesse/zammad-jev-triage/blob/8593209782234f727ad4a85af3723db903319d8c/policy.json)

## Limits and data handling

Customer article text goes to TypeSafe. The service writes to Zammad only for configured mappings. Experimental alpha (v0.1.2).

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 859320978223](https://github.com/gbesse/zammad-jev-triage/tree/8593209782234f727ad4a85af3723db903319d8c). Inspected the README, LICENSE and `jev_core.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
