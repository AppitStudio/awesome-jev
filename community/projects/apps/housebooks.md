# Housebooks

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted household finance app for bank statements, spending and net worth, with optional Jev classification of merchants and purchase emails.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/constantinchik/housebooks) |
| Tags | `Open source` · `Free source build` |
| Product homepage | [github.com/constantinchik/housebooks](https://github.com/constantinchik/housebooks) — source repository; run from source. |
| Pricing and access | Free to build and self-host under MIT. Core statement import works without AI. Optional Jev and other AI connections use the administrator's own provider access and may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-31. |
| Jev evidence | [finance/services/jev.py](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/finance/services/jev.py), [finance/mail/google_mail.py](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/finance/mail/google_mail.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [constantinchik](https://github.com/constantinchik). Independently curated. |
| Format | Self-hosted web app (Python, Docker) |
| Platform and availability | Self-hosted web app on macOS or Linux with Docker; browser interface. |
| Jev's role | Optional. jev-latest sorts merchants into categories and identifies purchase emails from Gmail senders and subjects. |
| Requirements | Docker; Python 3.11+ and Node.js 22 for the demo; optional TypeSafe and ChatGPT access; optional Gmail connection. |
| License | [MIT](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/LICENSE) |

## When to use

- You want household finances on a computer you control.
- You want imported receipts and merchant categories while retaining manual confirmation.

## How it works

The user uploads statements and confirms each import after the rows are checked against printed balances. User rules and previous decisions categorize spending first. When enabled, Jev helps classify merchants, and for connected Gmail accounts it checks senders and subjects to find purchase emails. The Jev client caches responses and rejects missing or invalid answers.

## Get started

Start a demo with invented data; it needs no bank or AI account:

```sh
git clone https://github.com/constantinchik/housebooks.git
cd housebooks
python3 -m venv .venv
.venv/bin/pip install -e '.[export,documents,google]'
(cd web && npm ci)
scripts/demo.sh
```

Open <http://127.0.0.1:4320>. For a persistent installation, follow the Docker deployment in the README and enable services under Admin → Connections.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/README.md)
- Jev integration: [finance/services/jev.py](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/finance/services/jev.py)
- Jev integration: [finance/mail/google_mail.py](https://github.com/constantinchik/housebooks/blob/410aabcde636265fae575b175fd6612befa100a6/finance/mail/google_mail.py)

## Limits and data handling

Built-in bank readers are mostly for Canadian banks, and receipt matching supports Gmail only. Enabling AI sends merchant names and, with Gmail, email senders and subjects to TypeSafe; other AI can receive statement content. The upstream README warns against exposing the app to the internet.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 410aabcde636](https://github.com/constantinchik/housebooks/tree/410aabcde636265fae575b175fd6612befa100a6). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
