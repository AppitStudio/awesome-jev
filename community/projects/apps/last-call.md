# Last Call by MustafaB3irat (Chrome extension that ranks open tabs to close, with optional Jev judgement)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Chrome extension that ranks your open tabs, gives a reason for each ("untouched for 4 days, about 680 MB"), merges duplicates, and closes or sleeps the ones you won't miss, with undo. Without a key everything runs offline on local signals; with a TypeSafe key, Jev adds a judgement on each tab from its title, cleaned address and usage stats.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/MustafaB3irat/last-call) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/MustafaB3irat/last-call#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build under MIT. Jev is optional and billed to your own TypeSafe key. Checked 2026-12-16. |
| Jev evidence | [`lib/jev.js`](https://github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/lib/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [MustafaB3irat](https://github.com/MustafaB3irat). Independently curated. |
| Format | Chrome extension (plain JavaScript, no build step) |
| Platform and availability | Google Chrome 121+ (Manifest V3, loaded unpacked). |
| Jev's role | Optional judge: with a key, Jev answers three typed questions per tab (still needed?, category, cost of closing) that feed the Let go / Not sure / Keep buckets. Without a key, local signals (idle time, visits, memory) decide. |
| Requirements | Chrome 121+ with developer mode. Optional TypeSafe key for Jev judgement. |
| License | [MIT](https://github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/LICENSE) |

## When to use

- You keep dozens of tabs open and want a ranked, explained list of what to close, with undo.
- Mismatch: if you expect Jev to do most of the work; it is an optional signal next to local heuristics.

## How it works

`lib/jev.js` sends one System One request per tab to `api.typesafe.ai/v1/systemone`, with a small concurrency pool and backoff on 429/529, asking a Noul (still needed), a Choice (tab category) and a Score (cost of closing). `lib/triage.js` combines those answers with idle time and visits. The active tab, pinned tabs and tabs playing audio are never suggested. Integration evidence: [`lib/jev.js`](https://github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/lib/jev.js).

## Get started

Clone the repository, load it unpacked in Chrome, and optionally add a TypeSafe key in Settings.

```sh
git clone https://github.com/MustafaB3irat/last-call.git
# chrome://extensions -> Developer mode -> Load unpacked -> choose last-call/
# optional: Settings -> add your TypeSafe key
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo GIF: [github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/docs/demo.gif](https://github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/docs/demo.gif)
- Triage logic: [github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/lib/triage.js](https://github.com/MustafaB3irat/last-call/blob/dbcbac3fbdee34d6a466be521162603e7e5a901e/lib/triage.js)

## Limits and data handling

With a key, each tab's title, cleaned address and usage stats go to TypeSafe; page contents, local addresses and `file://` pages are not sent. Created 2026-12-15; not on the Chrome Web Store at review time.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit dbcbac3fbdee](https://github.com/MustafaB3irat/last-call/tree/dbcbac3fbdee34d6a466be521162603e7e5a901e). Inspected the README, LICENSE, `lib/jev.js` and `lib/triage.js` at the pinned commit; the extension was not loaded on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
