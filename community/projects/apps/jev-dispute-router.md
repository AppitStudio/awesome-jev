# Jev Dispute Router by aayushg-007 (a fintech complaint triage demo: one Jev request answers nine typed questions and a policy in code routes the ticket)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A web demo for payment-complaint triage. A customer message goes to Jev in one request with nine typed questions, and `lib/policy.js` turns the probabilities into auto-route, route-with-agent-confirmation or hand-to-a-human, plus a priority and next actions. Fraud and takeover signals override everything, and Noul answers have an explicit unsure band. An eval harness over 40 labelled synthetic complaints reports accuracy, coverage-vs-accuracy curves, fraud precision/recall, latency and cost per 1,000 tickets. A mock mode shows the UI without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aayushg-007/jev-dispute-router) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://jev-dispute-router.vercel.app) |
| Pricing and access | Free live demo, no account needed (rate-limited per IP). Running your own copy needs a TypeSafe key or an OpenRouter key; calls are billed to you. Checked 2026-12-09. |
| Jev evidence | [`lib/jev.js`](https://github.com/aayushg-007/jev-dispute-router/blob/f6f7b239eb90495184014b11dcf1155d13236376/lib/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [aayushg-007](https://github.com/aayushg-007). Independently curated. |
| Format | Web app + eval harness (vanilla JS, Node, Vercel function) |
| Platform and availability | Hosted demo on Vercel; source runs locally on Node 20+ or deploys to your own Vercel project. |
| Jev's role | Answers nine typed questions about each complaint (category, fraud and account-takeover signals, wants a human, repeat contact, escalation threat, urgency, frustration); routing thresholds are plain code. |
| Requirements | A browser for the demo; to run it, Node 20+ and `TYPESAFE_API_KEY`, or an OpenRouter key with `TYPESAFE_BASE_URL=https://openrouter.ai/api` and `JEV_MODEL=typesafe/jev-1.14`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Support and fintech teams prototyping how typed probabilities and cost-of-error thresholds can route complaints.
- Mismatch: production dispute handling; it is a demo on synthetic US complaints.

## How it works

`lib/jev.js` is a raw HTTP client for `POST /v1/systemone` (default base `https://api.typesafe.ai`, model `jev-latest`) with backoff and a mock mode; `lib/questions.js` holds the question set and `lib/policy.js` the risk-scaled thresholds. The README says the hosted demo calls Jev through OpenRouter. Integration evidence: [`lib/jev.js`](https://github.com/aayushg-007/jev-dispute-router/blob/f6f7b239eb90495184014b11dcf1155d13236376/lib/jev.js).

## Get started

Try the live demo, or run it locally with your key (or in mock mode).

```sh
git clone https://github.com/aayushg-007/jev-dispute-router && cd jev-dispute-router
export TYPESAFE_API_KEY=...
npm run dev        # http://localhost:3000
npm run dev:mock   # no key, labelled fake answers
npm run eval
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [jev-dispute-router.vercel.app](https://jev-dispute-router.vercel.app)
- Eval harness: [github.com/aayushg-007/jev-dispute-router/tree/f6f7b239eb90495184014b11dcf1155d13236376/eval](https://github.com/aayushg-007/jev-dispute-router/tree/f6f7b239eb90495184014b11dcf1155d13236376/eval)
- Routing policy: [github.com/aayushg-007/jev-dispute-router/blob/f6f7b239eb90495184014b11dcf1155d13236376/lib/policy.js](https://github.com/aayushg-007/jev-dispute-router/blob/f6f7b239eb90495184014b11dcf1155d13236376/lib/policy.js)

## Limits and data handling

Complaint text typed into the demo is sent to Jev (through OpenRouter on the hosted demo). The dataset is 40 synthetic complaints, so the eval figures are illustrative. The repository has no licence file.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit f6f7b239eb90](https://github.com/aayushg-007/jev-dispute-router/tree/f6f7b239eb90495184014b11dcf1155d13236376). Inspected the README, the repository root (no licence file) and `lib/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
