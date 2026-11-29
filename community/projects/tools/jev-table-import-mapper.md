# jev-table-import-mapper by Guillaume Duvernay (maps an uploaded CSV's columns onto your table with exact matches first, then typed Jev yes/no questions)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small, dependency-free JavaScript library for file-import screens: it maps an uploaded CSV's columns onto your destination table and says how sure it is. Exact matches on normalised names are taken first; every remaining column pair becomes one typed yes/no question to Jev (plus a guard per incoming column) in a single call, and a greedy one-to-one pass keeps only mappings above a threshold, flagging the rest for a person. The README's real run mapped 10 of 10 fields from a 23-column export with 253 questions in one call. Includes a local demo bench.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/DuvInc/jev-table-import-mapper) |
| Maintainer | [Guillaume Duvernay](https://github.com/DuvInc). Independently curated. |
| Format | JavaScript library (ES modules, no dependencies) + local demo |
| Requirements | Node.js; an OpenRouter API key for the Jev stage (the exact-match stage and the demo run without one). |
| License | [MIT](https://github.com/DuvInc/jev-table-import-mapper/blob/bd38973f859132ea5911702b95f1c7be1772ff31/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev.mjs`](https://github.com/DuvInc/jev-table-import-mapper/blob/bd38973f859132ea5911702b95f1c7be1772ff31/lib/jev.mjs) at the pinned commit. |

## When to use

- Products with a CSV import step that want suggested column mappings with a confidence for each.
- Mismatch: full ETL or data cleaning; it only maps columns.

## How it works

`lib/jev.mjs` posts the state and questions to the OpenRouter Decisions API (`typesafe/jev-1.14` by default; endpoint and model overridable) and reads the probability of yes for each column pair. Integration evidence: [`lib/jev.mjs`](https://github.com/DuvInc/jev-table-import-mapper/blob/bd38973f859132ea5911702b95f1c7be1772ff31/lib/jev.mjs).

## Get started

Clone, add a key to `.env`, and run the demo, or copy the two library files into your own import flow.

```sh
git clone https://github.com/DuvInc/jev-table-import-mapper && cd jev-table-import-mapper
cp .env.example .env   # OPENROUTER_API_KEY
npm run demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo screenshot: [github.com/DuvInc/jev-table-import-mapper/blob/main/docs/demo.png](https://github.com/DuvInc/jev-table-import-mapper/blob/main/docs/demo.png)

## Limits and data handling

Column names and a few sample values from each uploaded file are sent to OpenRouter/TypeSafe for the Jev stage.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit bd38973f8591](https://github.com/DuvInc/jev-table-import-mapper/tree/bd38973f859132ea5911702b95f1c7be1772ff31). Inspected the README, LICENSE and `lib/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
