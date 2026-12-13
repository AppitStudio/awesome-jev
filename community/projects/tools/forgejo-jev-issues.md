# Forgejo Jev Issues by gbesse (Forgejo webhook service where Jev labels new issues as bug, feature, question or other)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A webhook service for Forgejo: it verifies the HMAC SHA-256 signature before parsing, asks Jev to classify the issue as `bug`, `feature`, `question` or `other`, and sends anything under a 0.9 threshold to `review`. It previews decisions by default; with `FORGEJO_APPLY=1` it adds only the configured label in an allowlisted repository.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/forgejo-jev-issues) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python webhook service |
| Requirements | Python 3.11+, a Forgejo instance, `FORGEJO_WEBHOOK_SECRET` and `TYPESAFE_API_KEY`; API token and label IDs only for apply mode. |
| License | [MIT](https://github.com/gbesse/forgejo-jev-issues/blob/7d8e71c47733f11bff0881ea8473c9621795d4cb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`app.py`](https://github.com/gbesse/forgejo-jev-issues/blob/7d8e71c47733f11bff0881ea8473c9621795d4cb/app.py) at the pinned commit. |

## When to use

- Self-hosted Forgejo projects that want first-pass issue labels with a review bucket.
- Mismatch: GitHub or GitLab, or multi-label triage.

## How it works

`app.py` posts the issue title and body to TypeSafe's System One API (`jev-1.13.0`) as a choice question and applies the threshold; responses contain no issue text. Integration evidence: [`app.py`](https://github.com/gbesse/forgejo-jev-issues/blob/7d8e71c47733f11bff0881ea8473c9621795d4cb/app.py).

## Get started

Try the demo, then run with a config behind a TLS reverse proxy.

```sh
python3 app.py --demo
python3 app.py --config examples/config.json   # binds 127.0.0.1:8090
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/gbesse/forgejo-jev-issues/blob/7d8e71c47733f11bff0881ea8473c9621795d4cb/examples/config.json](https://github.com/gbesse/forgejo-jev-issues/blob/7d8e71c47733f11bff0881ea8473c9621795d4cb/examples/config.json)

## Limits and data handling

Issue titles and bodies go to TypeSafe. The README says no live Forgejo host or Jev service has been exercised. Experimental alpha (v0.1.0).

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 7d8e71c47733](https://github.com/gbesse/forgejo-jev-issues/tree/7d8e71c47733f11bff0881ea8473c9621795d4cb). Inspected the README, LICENSE and `app.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
