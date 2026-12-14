# Focus by rhithesh (Chrome extension that blurs clickbait, scams and off-goal posts on YouTube, X and LinkedIn using Jev)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Write down what you're on YouTube, X or LinkedIn for, and Focus blurs clickbait, spam and posts that don't serve that goal; hover any item to see it anyway. One request judges every item in view, and a toolbar popup shows the week's tally. Works in Chrome and other Chromium browsers, with a Firefox temporary-add-on path from source.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rhithesh/youtube-focus) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://ff.hithesh.online) |
| Pricing and access | Free on the [Chrome Web Store](https://chromewebstore.google.com/detail/mfcjcbmgdedipgjenjcalfmmdnoejaik) with no key: requests go through the maker's free-tier proxy, which uses the project's own key and has per-IP and global daily caps (keyword rules stand in when a cap is hit). Optionally add your own OpenRouter or TypeSafe key so requests go direct. Checked 2026-12-14. |
| Jev evidence | [`background.js`](https://github.com/rhithesh/youtube-focus/blob/9c79140f9cf08b5152a4ec2396cbdd4c240db3da/background.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Free tier runs on the maker's key through the maker's proxy. No LICENSE file. Discovered via X ([post](https://x.com/hitheshramesh/status/2132344268585128338)). |
| Maintainer | [rhithesh](https://github.com/rhithesh) (Hithesh Ramesh). Independently curated. |
| Format | Browser extension (JavaScript, Manifest V3) |
| Platform and availability | Chrome Web Store extension (Chrome, Brave, Edge, Arc); Firefox 140+ as a temporary add-on from source. |
| Jev's role | Judge: for each item Jev answers two 4-level `score` questions (engagement bait, off-goal) and one `noul` (spam or scam). The extension's own thresholds and a minimum-confidence gate decide what blurs. |
| Requirements | A Chromium browser. No key needed for the free tier; your own OpenRouter or TypeSafe key is optional. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want their feeds filtered against goals they write themselves, with blurred items still one hover away.
- Mismatch: hard blocking or parental controls; nothing is removed, and the free tier falls back to keyword rules when its caps are hit.

## How it works

`background.js` batches every visible item's text (title, channel, post text up to 700 characters, author, engagement line) into one `/v1/systemone` request to the free-tier proxy, or straight to OpenRouter (`typesafe/jev-latest`) or TypeSafe when you add a key. An optional image pass sends thumbnails to a separate proxy route. Integration evidence: [`background.js`](https://github.com/rhithesh/youtube-focus/blob/9c79140f9cf08b5152a4ec2396cbdd4c240db3da/background.js).

## Get started

Install from the Chrome Web Store, pick a goal in onboarding, then reload any open YouTube, X or LinkedIn tab.

```sh
# store install: https://chromewebstore.google.com/detail/mfcjcbmgdedipgjenjcalfmmdnoejaik
# or from source: chrome://extensions → Developer mode → Load unpacked → this folder
git clone https://github.com/rhithesh/youtube-focus.git
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Product site: [ff.hithesh.online](https://ff.hithesh.online)
- Chrome Web Store: [chromewebstore.google.com/detail/mfcjcbmgdedipgjenjcalfmmdnoejaik](https://chromewebstore.google.com/detail/mfcjcbmgdedipgjenjcalfmmdnoejaik)
- Free-tier proxy route: [github.com/rhithesh/youtube-focus/blob/9c79140f9cf08b5152a4ec2396cbdd4c240db3da/landing/src/app/api/jev/route.ts](https://github.com/rhithesh/youtube-focus/blob/9c79140f9cf08b5152a4ec2396cbdd4c240db3da/landing/src/app/api/jev/route.ts)

## Limits and data handling

Without your own key, item text, your goals and (for the image pass) thumbnails go through the maker's Vercel proxy to OpenRouter/Jev; with a key they go straight to OpenRouter or TypeSafe. No LICENSE file on the reviewed commit, so the source is readable but not open-source licensed. The maker's download and cost figures are self-reported and not repeated here.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 9c79140f9cf0](https://github.com/rhithesh/youtube-focus/tree/9c79140f9cf08b5152a4ec2396cbdd4c240db3da). Inspected the README, `background.js` and the free-tier proxy route at the pinned commit and checked that the product site returns HTTP 200; the extension was not installed or run. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
