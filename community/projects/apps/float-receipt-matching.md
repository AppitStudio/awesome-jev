# Float receipt matching by Float Financial (Canadian spend-management platform; Jev finds receipts in Gmail and picks the right card transaction)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Float is a Canadian corporate card, business account and expense-management platform. Its co-founder reports that Jev now powers receipt chasing for every customer: Float finds receipts in a connected Gmail inbox and attaches them to the right card transaction, and when a receipt is hard to place Jev picks the matching one. Float reports automatic matching went from 85% to 88% in testing with zero wrong matches.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://floatcard.com) |
| Tags | `Closed source` · `Freemium` · `Commercial` |
| Product homepage | [floatcard.com](https://floatcard.com) |
| Pricing and access | [Pricing](https://floatcard.com/pricing): the Essentials plan is $0 CAD per user per month and lists automated receipt collection and matching; Professional is $10 CAD per user per month (starting at $100/month for the first 10 users) with a 90-day trial; Enterprise is priced on request. Built for Canadian businesses. Checked 2026-12-09. |
| Jev evidence | Vendor-reported: an X thread by Float co-founder Ruslan Nikolaev ([1/4](https://x.com/nikolaevra/status/2130423446769135741), [2/4](https://x.com/nikolaevra/status/2130423448329482513), [3/4](https://x.com/nikolaevra/status/2130423449298325633)) describes the Jev-powered receipt matching. Closed source — implementation not inspected. |
| Disclosure | Closed source: implementation not inspected; review limited to the vendor's public X thread and website. Commercial: paid plans offered. No affiliation with Float or TypeSafe AI. AI-assisted catalog review. Listing is not an endorsement. Not used on the review host. Discovered via X ([post](https://x.com/nikolaevra/status/2130423446769135741)). |
| Maintainer | Float Financial; Jev announcement by co-founder [Ruslan Nikolaev](https://x.com/nikolaevra). Independently curated. |
| Format | Hosted web and mobile app (part of the Float platform) |
| Platform and availability | Web and mobile apps; for businesses in Canada. Generally available ("live for every customer", per the vendor). |
| Jev's role | Matches receipts found in Gmail to card transactions, picking the right one when a receipt is hard to place. Other Float AI features (such as transaction coding) are not described as using Jev. |
| Requirements | A Float business account and a connected Gmail inbox for receipt collection. |
| License | Closed source; commercial service. |

## When to use

- Canadian businesses on Float that want card receipts collected from Gmail and matched without chasing employees.
- Mismatch: a standalone receipt tool, a developer integration, or businesses outside Canada.

## How it works

Per the vendor, Float scans a connected Gmail inbox for receipts and attaches each to the matching card transaction; when several transactions could fit, Jev chooses. The co-founder says Jev was chosen because it rejected a dashboard screenshot as a receipt (2%) where TypeSafe's Clef said 48%, and because each decision costs about a hundredth of a cent.

## Get started

Sign up at [floatcard.com](https://floatcard.com) and connect Gmail for receipt collection. Check [pricing](https://floatcard.com/pricing) for the plan that includes the features you need.

## Limits and data handling

Receipt matching reads email from the connected Gmail inbox; see Float's own privacy and security terms. The 85% → 88% matching figure and "zero wrong matches" are Float's own testing claims and were not checked. Not used on the review host.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) from the vendor's public X thread and the Float homepage and pricing page. Closed source; nothing was used or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not product claims. AI-assisted review.
