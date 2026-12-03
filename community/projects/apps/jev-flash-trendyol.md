# JEV Flash by Mervebeyazal (exit-intent coupon demo for a Trendyol-style shop; Jev picks the one product to offer, or none)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Turkish-language educational prototype, independent of Trendyol: an SDK scores how a shopper browses, builds a small pool of candidate products and, when the shopper is about to leave, asks Jev which single product deserves a short-lived one-time coupon, or `NO_OFFER`. Ships a 36-product demo store with a `/api/decide` endpoint and a Chrome extension that embeds the same SDK. Falls back to a local rule engine when there is no key or Jev fails.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Mervebeyazal/jev-flash) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://jev-flash-trendyol-demo.vercel.app/) |
| Pricing and access | Free live demo and MIT source; live Jev calls when self-hosted use your own TypeSafe key. Checked 2026-12-03. |
| Jev evidence | [`apps/trendyol-demo/api/decide.js`](https://github.com/Mervebeyazal/jev-flash/blob/118267085eaa7608276d3b84228f6a1e66842c46/apps/trendyol-demo/api/decide.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Mervebeyazal](https://github.com/Mervebeyazal). Independently curated. |
| Format | JavaScript SDK + demo store + Chrome extension (MV3) |
| Platform and availability | Live demo store on Vercel; self-hostable Node app and an unpacked Chrome extension. |
| Jev's role | Chooses one product from the candidate pool for the coupon, or no offer, with a confidence check. |
| Requirements | Node.js and npm; a TypeSafe API key on the server for live Jev decisions. |
| License | [MIT](https://github.com/Mervebeyazal/jev-flash/blob/118267085eaa7608276d3b84228f6a1e66842c46/LICENSE) |

## When to use

- Developers exploring a bounded "one offer or none" decision for e-commerce exit intent.
- Mismatch: a production coupon engine; the README says live Trendyol selectors are unverified and no conversion lift is claimed.

## How it works

`apps/trendyol-demo/api/decide.js` sends one `choice` question over the candidate products (plus a `noul` check) to `POST /v1/systemone` with `jev-latest`, keeping the key server-side and validating the answer against the pool. Integration evidence: [`apps/trendyol-demo/api/decide.js`](https://github.com/Mervebeyazal/jev-flash/blob/118267085eaa7608276d3b84228f6a1e66842c46/apps/trendyol-demo/api/decide.js).

## Get started

Install the workspace, add your key and run the demo store.

```sh
git clone https://github.com/Mervebeyazal/jev-flash && cd jev-flash
npm install && npm run build
echo 'TYPESAFE_API_KEY=...' > apps/trendyol-demo/.env
npm run dev -w apps/trendyol-demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [jev-flash-trendyol-demo.vercel.app/](https://jev-flash-trendyol-demo.vercel.app/)
- Experience write-up (Turkish): [github.com/Mervebeyazal/jev-flash/blob/main/docs/experience-engineering.md](https://github.com/Mervebeyazal/jev-flash/blob/main/docs/experience-engineering.md)

## Limits and data handling

Browsing signals and candidate products go to TypeSafe through your server. Brands and products are fictional, no payment is taken, and most of the code was written with Claude, as the README says.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 118267085eaa](https://github.com/Mervebeyazal/jev-flash/tree/118267085eaa7608276d3b84228f6a1e66842c46). Inspected the README, LICENSE and `apps/trendyol-demo/api/decide.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
