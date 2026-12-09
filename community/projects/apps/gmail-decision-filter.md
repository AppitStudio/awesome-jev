# gmail-decision-filter by Jason He (a Google Apps Script Gmail filter where a decision model such as Jev routes cold pitches, promos, applicants and newsletters)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Gmail filter you paste into Google Apps Script. It sends each new email with header signals (OAuth GCP project IDs of AI and CRM senders, SMTP sequencers, fake `Re:` subjects, plain-text API sends) to a decision model and routes it to your labels: cold pitches, promos and updates, and job applicants are archived, while newsletters stay in the inbox. New installs start with a 24-hour dry run, removing a label allowlists the sender, and verified AI-connector sends get an `AI-Written` badge. Providers are hot-swappable with an optional fallback.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jasonjche/gmail-decision-filter) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jasonjche/gmail-decision-filter#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply a provider key (Jev via a Vercel AI Gateway key) or use the optional free-tier Cloudflare Clef Worker proxy. Checked 2026-12-09. |
| Jev evidence | [`gas/Code.gs`](https://github.com/jasonjche/gmail-decision-filter/blob/cbae3805107b9468eee9c2b42180812bb7b7ef8b/gas/Code.gs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Jason He](https://github.com/jasonjche). Independently curated. |
| Format | Google Apps Script web app |
| Platform and availability | Google Apps Script web app in your own Google account (runs every minute on a trigger). |
| Jev's role | Optional provider: answers the typed routing questions about each email and its header signals; labels, archiving, dry run and learning rules are code. Cloudflare Clef, OpenAI, Anthropic, Gemini or any OpenAI-compatible endpoint can be used instead. |
| Requirements | A Google account with Apps Script and the Gmail API service enabled; for Jev a Vercel AI Gateway key (model `typesafe-ai/jev`). |
| License | [MIT](https://github.com/jasonjche/gmail-decision-filter/blob/cbae3805107b9468eee9c2b42180812bb7b7ef8b/LICENSE) |

## When to use

- Gmail users who want cold outreach and promo mail labelled and archived automatically, with probabilities instead of regexes.
- Mismatch: shared or Workspace-wide deployment, or mailboxes that must not leave Google.

## How it works

`gas/Code.gs` builds one decision payload per email and, for the `jev` provider, posts `{model, state, questions}` to `https://ai-gateway.vercel.sh/typesafe/v1/systemone` (Vercel AI Gateway's TypeSafe route), then reads the probabilities and applies thresholds and label rules in code. Integration evidence: [`gas/Code.gs`](https://github.com/jasonjche/gmail-decision-filter/blob/cbae3805107b9468eee9c2b42180812bb7b7ef8b/gas/Code.gs).

## Get started

Create an Apps Script project, paste the two files, enable the Gmail API service, deploy it as a web app for yourself, and pick Jev in Settings.

```sh
# script.google.com -> New project
# paste gas/Code.gs and gas/Settings.html
# Services -> + Gmail API
# Deploy -> New deployment -> Web app (Execute as: Me, Only myself)
node --test tests/pipeline.test.js
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Settings page: [github.com/jasonjche/gmail-decision-filter/blob/cbae3805107b9468eee9c2b42180812bb7b7ef8b/gas/Settings.html](https://github.com/jasonjche/gmail-decision-filter/blob/cbae3805107b9468eee9c2b42180812bb7b7ef8b/gas/Settings.html)
- Clef Worker proxy: [github.com/jasonjche/gmail-decision-filter/tree/cbae3805107b9468eee9c2b42180812bb7b7ef8b/workers/clef-proxy](https://github.com/jasonjche/gmail-decision-filter/tree/cbae3805107b9468eee9c2b42180812bb7b7ef8b/workers/clef-proxy)
- Tests: [github.com/jasonjche/gmail-decision-filter/tree/cbae3805107b9468eee9c2b42180812bb7b7ef8b/tests](https://github.com/jasonjche/gmail-decision-filter/tree/cbae3805107b9468eee9c2b42180812bb7b7ef8b/tests)

## Limits and data handling

Email content and headers are sent to the selected provider. The script runs with full access to your Gmail. Archiving is automatic after the dry-run period, so check labels before trusting it. Jev is reached through Vercel AI Gateway, not TypeSafe's API directly.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit cbae3805107b](https://github.com/jasonjche/gmail-decision-filter/tree/cbae3805107b9468eee9c2b42180812bb7b7ef8b). Inspected the README, LICENSE and `gas/Code.gs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
