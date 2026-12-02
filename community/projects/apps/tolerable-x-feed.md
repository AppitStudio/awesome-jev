# Tolerable X Feed by Nikko Gonzales (userscript that folds away engagement bait, promos, politics and showbiz on X, judged by Jev)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Tampermonkey or Violentmonkey userscript that reads your X timeline and collapses posts that exist only to farm replies or sell something. Jev scores every post from 0 to 1 for four filters (bait, promo, politics, showbiz), each with its own threshold; posts X labels as ads are caught from the page without any AI call. Collapsed posts show the author and can be opened with one click, your own posts are never classified, and scores are cached by post ID so nothing is paid for twice.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nikkoxgonzales/tolerable-x-feed) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/nikkoxgonzales/tolerable-x-feed#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (MIT); BYOK provider costs, about half a cent per 1,000 posts on hosted Jev per the README. Checked 2026-12-03. |
| Jev evidence | [`tolerable-x-feed.user.js`](https://github.com/nikkoxgonzales/tolerable-x-feed/blob/b9f302eedc61ee184b687654ba234f668f9ff0c5/tolerable-x-feed.user.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Nikko Gonzales (nikkoxgonzales)](https://github.com/nikkoxgonzales). Independently curated. |
| Format | Userscript (single `.user.js` file) |
| Platform and availability | Browser userscript (Tampermonkey or Violentmonkey) on x.com. |
| Jev's role | Classifies each timeline post against the bait, promo, politics and showbiz filters. |
| Requirements | Tampermonkey or Violentmonkey; an OpenRouter or TypeSafe API key, or a self-hosted System One server. |
| License | [MIT](https://github.com/nikkoxgonzales/tolerable-x-feed/blob/b9f302eedc61ee184b687654ba234f668f9ff0c5/LICENSE) |

## When to use

- X users who want a calmer timeline without keyword mute lists.
- Mismatch: if you do not want the text of timeline posts sent to OpenRouter or TypeSafe.

## How it works

`tolerable-x-feed.user.js` posts batches of timeline posts with one `noul` question per filter to OpenRouter's Decisions endpoint (`~typesafe/jev-latest`) or TypeSafe's API, then hides posts above each threshold. Integration evidence: [`tolerable-x-feed.user.js`](https://github.com/nikkoxgonzales/tolerable-x-feed/blob/b9f302eedc61ee184b687654ba234f668f9ff0c5/tolerable-x-feed.user.js).

## Get started

Install the userscript, pick a provider and paste your key in the settings panel on x.com.

```sh
# 1. Install Tampermonkey or Violentmonkey
# 2. Open https://raw.githubusercontent.com/nikkoxgonzales/tolerable-x-feed/main/tolerable-x-feed.user.js and accept the install
# 3. Open https://x.com, choose a provider, paste your key, click Test connection
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README efficiency study: [github.com/nikkoxgonzales/tolerable-x-feed#efficiency](https://github.com/nikkoxgonzales/tolerable-x-feed#efficiency)

## Limits and data handling

The text of posts in your timeline goes to the provider you choose. Filtering runs in your browser; nothing is stored off-device beyond the provider's own handling.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit b9f302eedc61](https://github.com/nikkoxgonzales/tolerable-x-feed/tree/b9f302eedc61ee184b687654ba234f668f9ff0c5). Inspected the README, LICENSE and `tolerable-x-feed.user.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
