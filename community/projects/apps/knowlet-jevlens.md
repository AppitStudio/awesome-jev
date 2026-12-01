# JevLens by Albert Hsieh (Chrome extension that badges X, Threads and article content with Jev signals for spam, engagement bait, AI content farms, bot-like accounts, political framing and adult promotion)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Manifest V3 Chrome extension that annotates articles and X/Twitter and Threads posts with typed Jev decisions, then shows badges and can mark, dim or collapse posts. Since v0.5 it also extracts up to three post images and analyses them locally (Chrome's built-in Prompt API, OCR and QR detection where available), so Jev sees structured image evidence instead of the raw image. There is no proxy: the extension calls TypeSafe directly with your key. The interface is in Traditional Chinese. Distinct from the listed k4its1t/jevlens evaluation tool.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/knowlet/jevlens) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/knowlet/jevlens#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-01. |
| Jev evidence | [`extension/lib/jev.js`](https://github.com/knowlet/jevlens/blob/87db54e15ba829bfd6301fea51522ee255c5f9f6/extension/lib/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | Albert Hsieh ([knowlet](https://github.com/knowlet)). Independently curated. |
| Format | Chrome MV3 extension (JavaScript) |
| Platform and availability | Chrome (Manifest V3), loaded unpacked from the repository; not in the Chrome Web Store. |
| Jev's role | Classifies each post or article into typed signals; the extension decides how to badge, dim or collapse. |
| Requirements | Chrome; a TypeSafe API key entered in the options page. |
| License | [MIT](https://github.com/knowlet/jevlens/blob/87db54e15ba829bfd6301fea51522ee255c5f9f6/LICENSE) |

## When to use

- Readers who want feed-level signals for spam, bait and adult promotion on X and Threads.
- Mismatch: fact-checking or moderation decisions; badges are model signals, not verdicts.

## How it works

`extension/lib/jev.js` builds the state (post text, minimal account context and sanitized image evidence) and posts it to `https://api.typesafe.ai/v1/systemone` with model `jev-latest`, with an optional deterministic local fallback. Integration evidence: [`extension/lib/jev.js`](https://github.com/knowlet/jevlens/blob/87db54e15ba829bfd6301fea51522ee255c5f9f6/extension/lib/jev.js).

## Get started

Load the `extension` folder unpacked in Chrome, then add your key in the options page.

```sh
git clone https://github.com/knowlet/jevlens
# chrome://extensions → Developer mode → Load unpacked → jevlens/extension
# Options → paste your TypeSafe API key
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Evaluation script and fixtures: [github.com/knowlet/jevlens/blob/main/scripts/jev-eval.mjs](https://github.com/knowlet/jevlens/blob/main/scripts/jev-eval.mjs)

## Limits and data handling

Visible post text and extracted image evidence go to TypeSafe; raw image URLs are not sent. The README warns that the key in `chrome.storage.local` is not secret storage.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 87db54e15ba8](https://github.com/knowlet/jevlens/tree/87db54e15ba829bfd6301fea51522ee255c5f9f6). Inspected the README, LICENSE and `extension/lib/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
