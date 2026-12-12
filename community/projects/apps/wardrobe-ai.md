# Wardrobe AI (local-first wardrobe where Jev evaluates potential purchases and ranks outfits from metadata)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A local-first wardrobe app: Gemini turns clothing photos into a fixed metadata taxonomy you review, and Jev then evaluates a potential purchase against what you already own (Compatibility, Use, Distinctiveness and Value scored independently, with the closest owned items) and ranks outfits, using metadata only, never the photos. Original images stay on your machine.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Allison0802/wardrobe-ai) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Allison0802/wardrobe-ai#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-12. |
| Jev evidence | [`scripts/jev-client.mjs`](https://github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/scripts/jev-client.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Allison0802](https://github.com/Allison0802) (Open Wardrobe contributors). Independently curated. |
| Format | Vite web app + Node.js API scripts |
| Platform and availability | Local web app (Vite + Node.js 22+) on your own machine. |
| Jev's role | Scores a potential purchase on Compatibility, Use, Distinctiveness and Value against the closest owned items, judges pairwise similarity and outfit compatibility, and ranks outfits, all from garment metadata only. |
| Requirements | Node.js 22+; a Gemini API key for photo analysis and your own TypeSafe API key for purchase evaluation and outfit ranking. |
| License | [MIT](https://github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/LICENSE) |

## When to use

- Deciding whether a garment adds something to your wardrobe, with separate scores instead of one opaque verdict.
- Mismatch: market-price or quality judgements (the Value rubric is explicitly personal wardrobe value only).

## How it works

`scripts/jev-client.mjs` builds Score and Noul questions with the official `@typesafe-ai/sdk` (rubrics for each purchase dimension, similarity and pairwise compatibility); `scripts/purchase-evaluation-api.mjs` and `scripts/outfit-decision-api.mjs` serve the results. Integration evidence: [`scripts/jev-client.mjs`](https://github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/scripts/jev-client.mjs).

## Get started

Clone, install, copy `.env.example` to `.env` with your Gemini and TypeSafe keys, then run the dev server.

```sh
git clone https://github.com/Allison0802/wardrobe-ai.git && cd wardrobe-ai
npm ci && cp .env.example .env   # GEMINI_API_KEY, TYPESAFE_API_KEY
npm run dev   # http://localhost:5173
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (quick start, review flow, configuration): [github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/README.md](https://github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/README.md)
- Purchase evaluation API: [github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/scripts/purchase-evaluation-api.mjs](https://github.com/Allison0802/wardrobe-ai/blob/7b79c1a28962b790a778926b726f1e73ce95ffb6/scripts/purchase-evaluation-api.mjs)
- Screenshots: [github.com/Allison0802/wardrobe-ai/tree/7b79c1a28962b790a778926b726f1e73ce95ffb6/docs/screenshots](https://github.com/Allison0802/wardrobe-ai/tree/7b79c1a28962b790a778926b726f1e73ce95ffb6/docs/screenshots)

## Limits and data handling

Photos go to Gemini for metadata extraction; only metadata (and the asking price) goes to TypeSafe. Keys stay in your local `.env`. Automatic garment segmentation is limited, so backgrounds and overlapping garments can remain in crops.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 7b79c1a28962](https://github.com/Allison0802/wardrobe-ai/tree/7b79c1a28962b790a778926b726f1e73ce95ffb6). Inspected the README, LICENSE and `scripts/jev-client.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
