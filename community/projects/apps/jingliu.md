# JingLiu (净流) by tinchak0207 (Chrome extension that ranks text feeds with Jev and hides most items)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome extension (README in Chinese) for scrolling text feeds: before items appear, Jev scores them against your preference prompt and each site keeps only the top-ranked ones (80% removed by default, adjustable with a slider). It has global filtering with block and allow lists, a custom judging prompt, a log of removed items, and shows items unchanged when a call times out or fails. Early version: the author says ranking and the slider haven't been fully tested in a real browser, and logged-in sites such as X, Reddit and Zhihu aren't adapted yet.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tinchak0207/JingLiu) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/tinchak0207/JingLiu#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); Jev calls use your own TypeSafe key. Checked 2026-12-04. |
| Jev evidence | [`extension/background.js`](https://github.com/tinchak0207/JingLiu/blob/e8e6430467b13c33402452e2a5a0c774998755a9/extension/background.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [tinchak0207](https://github.com/tinchak0207). Independently curated. |
| Format | Chrome extension (Manifest V3, JavaScript) |
| Platform and availability | Desktop Chrome, loaded unpacked from source (`extension/`). |
| Jev's role | Scores each visible feed item against your preference so the extension can keep the top-ranked share. |
| Requirements | Desktop Chrome; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Readers who want a quieter text feed on sites the extension supports.
- Mismatch: logged-in feeds such as X or Reddit (not adapted yet), or Firefox.

## How it works

`extension/background.js` sends the preference prompt and a batch of item texts to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`) and ranks items by the returned scores. Integration evidence: [`extension/background.js`](https://github.com/tinchak0207/JingLiu/blob/e8e6430467b13c33402452e2a5a0c774998755a9/extension/background.js).

## Get started

Load the `extension/` folder unpacked in Chrome and paste your key in the settings page.

```sh
git clone https://github.com/tinchak0207/JingLiu
# chrome://extensions -> Developer mode -> Load unpacked -> JingLiu/extension
# extension icon -> settings -> paste your TypeSafe key
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Extension source: [github.com/tinchak0207/JingLiu/tree/main/extension](https://github.com/tinchak0207/JingLiu/tree/main/extension)

## Limits and data handling

Item text (up to 600 characters each) from sites not on the blocklist goes to TypeSafe; mail, chat and payment sites are blocked by default. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit e8e6430467b1](https://github.com/tinchak0207/JingLiu/tree/e8e6430467b13c33402452e2a5a0c774998755a9). Inspected the README, licence status (no licence file) and `extension/background.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
