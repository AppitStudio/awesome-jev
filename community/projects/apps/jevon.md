# Jevon by Murad Abdulkadyrov (message-classification dashboard: Jev labels spreadsheet messages, with optional side-by-side comparison against a Dify app)

[All projects](../README.md) · [Web apps](README.md#web-apps)

React dashboard built with the AI SDK. Upload an Excel workbook of messages and labels, pick a sample size, and Jev classifies each message into one of the spreadsheet's categories, streaming results with confidence, latency and estimated input-token cost; charts show category distributions and confidence. Compare mode runs the same messages through a Dify chat app for agreement and cost side by side.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/murabcd/jevon) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/murabcd/jevon#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply a TypeSafe key (and optional Dify credentials). No hosted version. Checked 2026-11-29. |
| Jev evidence | [`server/api.ts`](https://github.com/murabcd/jevon/blob/510975766382f558a2863ccbc1778831e5be9f78/server/api.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Murad Abdulkadyrov](https://github.com/murabcd). Independently curated. |
| Format | TypeScript web app (React, Vite, AI SDK) |
| Platform and availability | Local web app (Vite dev/preview server with a server API); no production deployment configured. |
| Jev's role | Jev (`jev-1.13.0`, via the AI SDK TypeSafe provider) picks one category per message and reports confidence; the dashboard aggregates the results. |
| Requirements | Bun and a TypeSafe API key; Dify credentials for Compare mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teams testing whether Jev can label their support or feedback messages before wiring it in.
- Mismatch: hosted use; the API currently runs only through the Vite server.

## How it works

`server/api.ts` creates the model with `createTypeSafeAi(...).evaluationModel('jev-1.13.0')`, asks for one category from the imported labels and estimates cost from billable input tokens. Integration evidence: [`server/api.ts`](https://github.com/murabcd/jevon/blob/510975766382f558a2863ccbc1778831e5be9f78/server/api.ts).

## Get started

Install with Bun, add your TypeSafe key to `.env.local`, and run the dev server.

```sh
git clone https://github.com/murabcd/jevon && cd jevon
bun install
cp .env.example .env.local   # add TYPESAFE_API_KEY
bun run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Screenshot: [github.com/murabcd/jevon/blob/main/preview/jevon.png](https://github.com/murabcd/jevon/blob/main/preview/jevon.png)

## Limits and data handling

Sampled messages are sent to TypeSafe (and Dify in Compare mode); results stay in browser memory. Spreadsheet labels are reference annotations. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 510975766382](https://github.com/murabcd/jevon/tree/510975766382f558a2863ccbc1778831e5be9f78). Inspected the README and `server/api.ts` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
