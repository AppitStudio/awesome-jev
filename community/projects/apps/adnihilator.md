# Adnihilator (a Chrome extension that hides Facebook feed ads, including unlabelled ones, by having Jev judge each post)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Manifest V3 Chrome extension for the Facebook news feed. It reads each post's label, call-to-action buttons, link domains and ad-slot markers, sends posts with ad evidence to Jev in batches, and hides a post when Jev rates it as sponsored, or when it sits in the ad slot with no readable label and its content scores as promotional. Borderline posts can optionally get a second opinion from Claude. An accuracy dashboard and an audit mode let you measure precision and recall yourself; the maintainer's own audit found 13 of 14 ads hidden and none of 43 normal posts. Without a Jev key it falls back to label-only rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/alohatracker/adnihilator) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/alohatracker/adnihilator#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe key (and optionally an Anthropic key); usage is billed to your accounts. Checked 2026-12-07. |
| Jev evidence | [`src/lib.js`](https://github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/src/lib.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [alohatracker](https://github.com/alohatracker). Independently curated. |
| Format | Chrome Manifest V3 extension (JavaScript), built from source |
| Platform and availability | Chrome (and Chromium browsers), loaded unpacked from a source build; no Chrome Web Store listing was found when checked. |
| Jev's role | Answers two yes/no questions per post (is it a paid ad; is the content promotional, ignoring the label) and one choice question on the ad format; code turns those into hide or show with fixed thresholds. |
| Requirements | Chrome or another Chromium browser, Node.js and npm to package it, a TypeSafe API key for Jev judgements, optionally an Anthropic key. |
| License | [MIT](https://github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/LICENSE) |

## When to use

- Facebook users who want feed ads hidden, including ones without a readable "Sponsored" label, and are fine paying small Jev costs.
- Mismatch: blocking ads elsewhere on the web; it only targets the Facebook feed and may break when Facebook changes its page.

## How it works

`src/lib.js` builds one request per post with model `jev-latest`, the redacted post features as state and three questions (`is_sponsored` and `is_promotional` as noul, `ad_format` as choice), and posts it to `https://api.typesafe.ai/v1/systemone`; decisions are cached for seven days and the hide rules run in code. Integration evidence: [`src/lib.js`](https://github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/src/lib.js).

## Get started

Build the extension, load it unpacked in Chrome, then paste your TypeSafe key on the settings page and press Test.

```sh
git clone https://github.com/alohatracker/adnihilator.git && cd adnihilator
npm install
npm test
npm run package   # then chrome://extensions → Developer mode → Load unpacked → fb-ad-killer/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Privacy notes: [github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/PRIVACY.md](https://github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/PRIVACY.md)
- Draft store listing: [github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/CHROMEWEBSTORE.md](https://github.com/alohatracker/adnihilator/blob/1a1972aa208b915c6921ce2eaf34828cd7b753f1/CHROMEWEBSTORE.md)

## Limits and data handling

Post text, author and creative go to TypeSafe (and to Anthropic if enabled) only for posts with ad evidence; other posts are blanked before sending (see PRIVACY.md). The accuracy figures are the maintainer's, from one account, one region, English only. It changes how a third-party site displays, which that site may not welcome.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 1a1972aa208b](https://github.com/alohatracker/adnihilator/tree/1a1972aa208b915c6921ce2eaf34828cd7b753f1). Inspected the README, LICENSE and `src/lib.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
