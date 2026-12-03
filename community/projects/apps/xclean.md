# XClean by YSoung99 (Chrome extension that hides ad, affiliate-spam and promo-account posts on X, with Jev judging what local filters miss)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Korean-language Manifest V3 Chrome extension for the main feed on x.com: an instant local keyword and account filter runs first, then Jev judges the remaining nearby posts in batches of 30 and hides likely ads with a one-line summary bar, thumbnail and text preview. Uncertain posts get a one-click feedback bar. Includes allow and block lists, custom keywords, JSON backup and gateway presets (LLM Gateway, Vercel AI Gateway, Pydantic AI Gateway or TypeSafe direct). A fork of the listed TypeSafe Adblock, redesigned for X.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/YSoung99/xclean) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/YSoung99/xclean#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; BYOK Jev or gateway costs. Not on the Chrome Web Store. Checked 2026-12-03. |
| Jev evidence | [`src/typesafe.js`](https://github.com/YSoung99/xclean/blob/1e83d7bf574e94f089fdc84a78fdac2b4da929d2/src/typesafe.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [YSoung99](https://github.com/YSoung99). Independently curated. |
| Format | Chrome extension (Manifest V3, plain ES modules) |
| Platform and availability | Chrome (load unpacked); x.com and twitter.com main feed. |
| Jev's role | Gives each remaining feed post a probability that it is an ad or promotion; posts over your threshold are hidden. |
| Requirements | Chrome; a TypeSafe key or a key for one of the supported gateways. |
| License | [MIT](https://github.com/YSoung99/xclean/blob/1e83d7bf574e94f089fdc84a78fdac2b4da929d2/LICENSE) |

## When to use

- X users who want promo and affiliate posts folded away with a preview, not silently deleted.
- Mismatch: other sites; it only inspects the x.com main feed.

## How it works

`src/typesafe.js` builds batched `noul` requests for `jev-latest` and sends them to `/v1/systemone` on the chosen gateway or `api.typesafe.ai`; `src/background.js` holds the key and caches verdicts for the browser session. Integration evidence: [`src/typesafe.js`](https://github.com/YSoung99/xclean/blob/1e83d7bf574e94f089fdc84a78fdac2b4da929d2/src/typesafe.js).

## Get started

Clone, load the folder as an unpacked extension and add a key in the popup.

```sh
git clone https://github.com/YSoung99/xclean
# chrome://extensions -> Developer mode -> Load unpacked -> select xclean/
# popup: Gateway & API -> choose a gateway, paste key, Test
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Upstream it was forked from: [github.com/realZachi/typesafe-adblock](https://github.com/realZachi/typesafe-adblock)

## Limits and data handling

Text of feed posts near the viewport goes to TypeSafe or your chosen gateway. The LICENSE copyright line names Mahmoud Ali Khan rather than the repo owner; the README credits realZachi/typesafe-adblock as the base.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 1e83d7bf574e](https://github.com/YSoung99/xclean/tree/1e83d7bf574e94f089fdc84a78fdac2b4da929d2). Inspected the README, LICENSE and `src/typesafe.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
