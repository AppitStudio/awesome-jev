# Mastodon Jev Report Triage by gbesse (advisory urgent, standard or review priority for Mastodon moderation reports)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A service that gives Mastodon moderators an advisory priority for each new report (`urgent`, `standard` or `review`). It verifies the `report.created` webhook signature, sends the reported posts and reporter comment to Jev, then discards the text; it never resolves reports or sanctions anyone. Large cases go straight to review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/mastodon-jev-report-triage) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python webhook service |
| Requirements | Python 3 with `requirements.txt`, a Mastodon admin webhook, `TYPESAFE_API_KEY`, `MASTODON_WEBHOOK_SECRET` and `JEV_INGEST_TOKEN`. |
| License | [MIT](https://github.com/gbesse/mastodon-jev-report-triage/blob/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/gbesse/mastodon-jev-report-triage/blob/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e/jev.py) at the pinned commit. |

## When to use

- Small Mastodon instances that want reports sorted so urgent ones are seen first.
- Mismatch: automated enforcement; it only suggests a priority.

## How it works

`jev.py` posts the report's posts, rules and comment to TypeSafe's System One API (`jev-1.13.0`) as a choice question; `service.py` keeps only report ID, category, digest and decision in SQLite. Integration evidence: [`jev.py`](https://github.com/gbesse/mastodon-jev-report-triage/blob/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e/jev.py).

## Get started

Install, set the secrets, and run the service behind your proxy.

```sh
python3 -m pip install -r requirements.txt
python3 app.py --demo
python3 app.py --serve   # 127.0.0.1:8100
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example report: [github.com/gbesse/mastodon-jev-report-triage/blob/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e/examples/report.json](https://github.com/gbesse/mastodon-jev-report-triage/blob/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e/examples/report.json)

## Limits and data handling

Reported post text and reporter comments go to TypeSafe. The README says it was tested with synthetic input only, not a live Mastodon server.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 41dd4e24593b](https://github.com/gbesse/mastodon-jev-report-triage/tree/41dd4e24593bbaf0a32ed46c75871851b6b7cb6e). Inspected the README, LICENSE and `jev.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
