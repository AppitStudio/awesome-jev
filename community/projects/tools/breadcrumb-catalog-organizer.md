# Breadcrumb by anaverse (Jev suggests a category for every product with a probability, and a person approves each move)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A small web app for tidying a store's product categories: upload a product CSV and the category paths you allow, Jev picks the most likely path for each product with a probability, and you approve or reject every move before exporting a CSV. A simulated preview runs without a key. Built around Shopify-style exports.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anaverse/shopify-catalog-organizer) |
| Maintainer | [anaverse](https://github.com/anaverse). Independently curated. |
| Format | React (Vite) web app + Node.js server |
| Requirements | Node.js and npm; a TypeSafe API key for live runs (`jev-1.13.0` pinned, `JEV_MODEL` to override). Production live mode also needs a `JEV_ACCESS_TOKEN`. |
| License | [MIT](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/index.js`](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/index.js) at the pinned commit. |

## When to use

- Cleaning up drifted product categories with a human approving every change and a probability to triage by.
- Mismatch: direct writes to a live store; it exports a CSV and does not call the Shopify API.

## How it works

`server/jev.js` builds one Choice question per product over the normalised category list; `server/index.js` posts the batch to TypeSafe's `/v1/systemone` with the key held on the server, validates that every answer is one of the allowed paths, and returns probabilities to the review screen. Integration evidence: [`server/index.js`](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/index.js).

## Get started

Run the simulated preview, then add a key and choose Live Jev.

```sh
git clone https://github.com/anaverse/shopify-catalog-organizer.git && cd shopify-catalog-organizer
npm install
npm run dev        # simulated preview
cp .env.example .env   # TYPESAFE_API_KEY, then choose "Live Jev"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Request building: [github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/jev.js](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/jev.js)
- Access gate: [github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/access.js](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/server/access.js)
- Tests: [github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/tests/catalog.test.js](https://github.com/anaverse/shopify-catalog-organizer/blob/c432ae93de508791612aacaa099515069d8c0611/tests/catalog.test.js)

## Limits and data handling

Product titles, descriptions and your category list go to TypeSafe. The simulated preview's results are authored examples, labelled as such in the app. Category libraries are limited to 2 to 30 paths.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit c432ae93de50](https://github.com/anaverse/shopify-catalog-organizer/tree/c432ae93de508791612aacaa099515069d8c0611). Inspected the README, LICENSE and `server/index.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
