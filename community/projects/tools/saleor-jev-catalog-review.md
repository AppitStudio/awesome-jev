# Saleor Jev Catalog Review by gbesse (Saleor webhook service that reviews product text with Jev and writes the decision to private metadata)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An experimental Saleor app service: it verifies JWS-signed `PRODUCT_CREATED`/`PRODUCT_UPDATED` webhooks, asks Jev whether the product text meets your policy, and writes the decision to the product's private metadata. It never publishes or blocks a product automatically, low-probability answers stay in review, and unchanged text under the same policy is skipped before another Jev call.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/saleor-jev-catalog-review) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Node.js service |
| Requirements | Node.js with `npm ci`; `TYPESAFE_API_KEY`, `SALEOR_API_URL` and a Saleor app token with `MANAGE_PRODUCTS`. |
| License | [MIT](https://github.com/gbesse/saleor-jev-catalog-review/blob/3d7348db6b0db860c600a8eca37eaf50d1da0ee8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision.mjs`](https://github.com/gbesse/saleor-jev-catalog-review/blob/3d7348db6b0db860c600a8eca37eaf50d1da0ee8/decision.mjs) at the pinned commit. |

## When to use

- Saleor shops that want a policy check on product copy recorded for a human reviewer.
- Mismatch: automatic moderation; it only writes a decision to metadata.

## How it works

`decision.mjs` posts the product name and description to TypeSafe's System One API (`jev-1.13.0`); `saleor.mjs` verifies the webhook and writes private metadata. Integration evidence: [`decision.mjs`](https://github.com/gbesse/saleor-jev-catalog-review/blob/3d7348db6b0db860c600a8eca37eaf50d1da0ee8/decision.mjs).

## Get started

Run the offline example, then start the service and register the webhook.

```sh
node examples/offline-catalog.mjs   # no key, no network
npm ci && npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Offline example: [github.com/gbesse/saleor-jev-catalog-review/blob/3d7348db6b0db860c600a8eca37eaf50d1da0ee8/examples/offline-catalog.mjs](https://github.com/gbesse/saleor-jev-catalog-review/blob/3d7348db6b0db860c600a8eca37eaf50d1da0ee8/examples/offline-catalog.mjs)

## Limits and data handling

Product names and descriptions go to TypeSafe. Community alpha (v0.1.2).

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 3d7348db6b0d](https://github.com/gbesse/saleor-jev-catalog-review/tree/3d7348db6b0db860c600a8eca37eaf50d1da0ee8). Inspected the README, LICENSE status and `decision.mjs` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
