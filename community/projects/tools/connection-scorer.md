# Connection Scorer

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Next.js app that scores a LinkedIn or CRM contact list against a sender's positioning using five fixed Jev questions per contact and plain-code tiers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hdaguerre/connection-scorer) |
| Maintainer | [hdaguerre](https://github.com/hdaguerre). Independently curated. |
| Format | Next.js app (TypeScript; no license file) |
| Requirements | Node.js and `TYPESAFE_API_KEY` (mock mode without a key). |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev.ts`](https://github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/lib/jev.ts) at the pinned commit. |

## When to use

- You want to prioritize outreach by scoring any contact CSV with Jev answers turned into tiers.
- You want to see which contact fields Jev reads before anything is sent.

## How it works

Uploaded CSV rows are mapped client-side; Jev answers role, company type, never-target, big brand and fit (`lib/jev.ts`), and `lib/tiers.ts` maps answers to tiers. Integration evidence: [`lib/jev.ts`](https://github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/lib/jev.ts).

## Get started

Install, set `TYPESAFE_API_KEY` (otherwise mock mode), and run the dev server.

```sh
git clone https://github.com/hdaguerre/connection-scorer.git
cd connection-scorer
npm install
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/lib/jev.ts](https://github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/lib/jev.ts)
- Project README: [github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/README.md](https://github.com/hdaguerre/connection-scorer/blob/6f7be0baa4093618aa5bb0546570d173a9d1d1b6/README.md)

## Limits and data handling

No license file, so no open-source license is granted. README says names, emails and profile URLs stay in the browser and only job title, company and related fields go to Jev. Company enrichment uses n8n/Apify/Claude outside Jev.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 6f7be0baa409](https://github.com/hdaguerre/connection-scorer/tree/6f7be0baa4093618aa5bb0546570d173a9d1d1b6). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
