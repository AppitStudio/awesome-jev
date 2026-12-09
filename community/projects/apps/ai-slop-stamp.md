# AI-SLOP by Weizhi Wang (a Chrome extension that stamps AI slop, clickbait covers and shill posts on Xiaohongshu and X, with TypeSafe Jev as an optional decision provider)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Manifest V3 Chrome extension for Xiaohongshu (RedNote) and X. As you scroll feeds and comment sections it scores each card's cover image and copy and slams a transparent `SLOP` stamp (or a red X or badge) on AI slop, clickbait covers, soft ads, shill replies and engagement-bait templates, with one-click peek, a live page "SLOP concentration" meter, optional stamp sound and a privacy blur for screen recordings. Xiaohongshu cards in the 30–70% gray zone are rechecked against their full note body under strict rate limits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Popcornnnnnnnn/ai-slop) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Popcornnnnnnnn/ai-slop#readme) (source-built; no separate product site verified). |
| Pricing and access | Free under MIT; you bring a Google AI Studio key (default) or a TypeSafe key for Jev (`jev-latest`), and pay that provider's usage. Checked 2026-12-09. |
| Jev evidence | [`core/decision-api.js`](https://github.com/Popcornnnnnnnn/ai-slop/blob/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/core/decision-api.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Weizhi Wang](https://github.com/Popcornnnnnnnn). Independently curated. |
| Format | Chrome extension (JavaScript, Manifest V3) |
| Platform and availability | Chrome (Manifest V3) extension, loaded unpacked from the GitHub release or a clone; works on xiaohongshu.com and x.com. |
| Jev's role | Optional provider: scores feed cards, cover images and replies for AI slop, clickbait and shilling; the threshold, stamp overlay, meter and rate limits are code. Google `gemini-decision-1` is the default provider. |
| Requirements | Chrome or another Chromium browser with Developer mode, and a provider key: Google AI Studio (`gemini-decision-1`) or TypeSafe (`jev-latest` at `https://api.typesafe.ai/v1/systemone`). |
| License | [MIT](https://github.com/Popcornnnnnnnn/ai-slop/blob/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/LICENSE) |

## When to use

- Xiaohongshu or X readers who want AI-generated and clickbait posts flagged in place rather than hidden.
- Mismatch: other sites (Zhihu, Bilibili and Weibo are only planned) or anyone who can't send feed text and images to a model provider.

## How it works

`core/decision-api.js` is one Decisions client for both providers; selecting the TypeSafe Jev tab in the popup switches it to `jev-latest` at `https://api.typesafe.ai/v1/systemone`, and `core/channel-registry.js` supplies the per-platform questions and rubrics. The key and verdict cache stay in `chrome.storage.local`. Integration evidence: [`core/decision-api.js`](https://github.com/Popcornnnnnnnn/ai-slop/blob/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/core/decision-api.js).

## Get started

Download the v0.3.0 release zip (or clone), load it unpacked, then paste a key in the toolbar popup and pick a provider.

```sh
git clone https://github.com/Popcornnnnnnnn/ai-slop
# chrome://extensions -> Developer mode -> Load unpacked -> select ai-slop/
# toolbar icon -> TypeSafe Jev tab -> paste key -> Save
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Release v0.3.0: [github.com/Popcornnnnnnnn/ai-slop/releases/tag/v0.3.0](https://github.com/Popcornnnnnnnn/ai-slop/releases/tag/v0.3.0)
- Chinese README: [github.com/Popcornnnnnnnn/ai-slop/blob/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/README.zh-CN.md](https://github.com/Popcornnnnnnnn/ai-slop/blob/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/README.zh-CN.md)
- Tests: [github.com/Popcornnnnnnnn/ai-slop/tree/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/tests](https://github.com/Popcornnnnnnnn/ai-slop/tree/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f/tests)

## Limits and data handling

Feed text, cover images and (for gray-zone Xiaohongshu cards) full note bodies are sent to the selected provider. The gray-zone recheck fetches note pages in the background, capped at about 10 per minute with a 10-minute circuit breaker on verification or rate-limit signals; check the sites' terms before relying on it. The default provider is Google's model, not Jev, and verdicts are the model's opinion.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit c23fcf1cd8b5](https://github.com/Popcornnnnnnnn/ai-slop/tree/c23fcf1cd8b58d9faf7bcbc5ac3bffce91c1107f). Inspected the README, LICENSE, `core/decision-api.js` and `popup.html` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
