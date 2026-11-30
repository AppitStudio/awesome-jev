# Voice To Momentum by Aastha Singh (customer-feedback triage prototype: Jev assesses category, area, impact and follow-up; explicit rules decide the route)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Small product prototype for PMs. Paste up to 15 feedback excerpts, set your own categories, destinations and product areas, and Jev assesses each excerpt's category, product area, explicit impact and whether it needs follow-up; explicit rules then send it to a destination or to review, and you can inspect the question contract, approve or reopen routes, correct categories and export. A local demo mode makes no Jev calls. The README marks it an early prototype: live request handling was tested with mocked responses and real Jev outputs have not been validated, with no accuracy claims.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aastha0208/voice-to-momentum) |
| Maintainer | [Aastha Singh](https://github.com/aastha0208). Independently curated. |
| Format | Node.js local server and Cloudflare Worker (no dependencies) |
| Requirements | Node.js 20+; a TypeSafe API key for live mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`worker/index.js`](https://github.com/aastha0208/voice-to-momentum/blob/5bdf84c8791e9e62c1cb62d656a97100964425c5/worker/index.js) at the pinned commit. |

## When to use

- Product managers exploring rule-plus-model triage of customer feedback.
- Mismatch: production feedback routing; it is an early, unvalidated prototype.

## How it works

`worker/index.js` posts the excerpts and the configured questions to `https://api.typesafe.ai/v1/systemone` with `jev-latest` and applies the routing rules to the answers. Integration evidence: [`worker/index.js`](https://github.com/aastha0208/voice-to-momentum/blob/5bdf84c8791e9e62c1cb62d656a97100964425c5/worker/index.js).

## Get started

Run the local server and try the demo conversation (no Jev calls in demo mode).

```sh
git clone https://github.com/aastha0208/voice-to-momentum && cd voice-to-momentum
node scripts/local-server.mjs   # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live setup notes: [github.com/aastha0208/voice-to-momentum/blob/main/SETUP.md](https://github.com/aastha0208/voice-to-momentum/blob/main/SETUP.md)

## Limits and data handling

Feedback excerpts are sent to TypeSafe in live mode. The hosted app is private. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 5bdf84c8791e](https://github.com/aastha0208/voice-to-momentum/tree/5bdf84c8791e9e62c1cb62d656a97100964425c5). Inspected the README, licence status (no licence file) and `worker/index.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
