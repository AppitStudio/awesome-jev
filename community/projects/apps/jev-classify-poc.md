# jev-classify-poc

[All projects](../README.md) · [Web apps](README.md#web-apps)

Zero-dependency local Node.js web workbench for testing Jev classification on custom context, questions, and Vietnamese or general customer messages with latency and cost readouts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chauvoluuhuong/jev-classify-poc) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/chauvoluuhuong/jev-classify-poc#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-18. |
| Jev evidence | [`lib/providers.mjs`](https://github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/lib/providers.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [chauvoluuhuong](https://github.com/chauvoluuhuong). Independently curated. |
| Format | Local web app (Node.js 20+, zero dependencies, MIT) |
| Platform and availability | Web browser via local Node.js server (`http://127.0.0.1:4870`) |
| Jev's role | Calls TypeSafe Jev (`jev-latest`, `jev-1.16.0`, `jev-1.14.0`, `jev-1.13.0`) directly or via OpenRouter or Vercel AI Gateway to display decisions, confidence, option probabilities, latency, tokens, and cost. |
| Requirements | Node.js 20+ and `TYPESAFE_API_KEY` (or OpenRouter / Vercel AI Gateway key). |
| License | [MIT](https://github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/LICENSE) |

## When to use

- Prototyping Jev classification criteria and inspecting full probability distributions, latency, and token cost locally.
- Testing Vietnamese shop messages (including abbreviations and missing diacritics) against Jev before building a production router.

## How it works

`lib/providers.mjs` and `lib/client.mjs` send structured classification requests from a local Node server to `https://api.typesafe.ai/v1/systemone` by default, with optional provider switches for OpenRouter (`/api/v1/decisions`) and Vercel AI Gateway. Keys are stored locally in `.env` (mode `0600`) and never sent anywhere except the selected provider. Integration evidence: [`lib/providers.mjs`](https://github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/lib/providers.mjs).

## Get started

Clone the repository and run `npm start` with Node.js 20 or later (no `npm install` needed).

```sh
git clone https://github.com/chauvoluuhuong/jev-classify-poc.git
cd jev-classify-poc
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/README.md](https://github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/README.md)
- Provider definitions: [github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/lib/providers.mjs](https://github.com/chauvoluuhuong/jev-classify-poc/blob/ab536699d3679d06cc75df7bfd82c449a78728c9/lib/providers.mjs)

## Limits and data handling

The UI is in Vietnamese (code and README are in English). Messages entered in the workbench are sent to TypeSafe, OpenRouter, or Vercel AI Gateway; do not paste restricted customer data. Local server not run on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit ab536699d367](https://github.com/chauvoluuhuong/jev-classify-poc/tree/ab536699d3679d06cc75df7bfd82c449a78728c9). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
