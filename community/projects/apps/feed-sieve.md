# Feed Sieve by nebanche (Chrome extension that screens X Home posts with a Jev yes/no question before showing them)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Chrome extension inspired by Bouncer that filters posts on X Home (For You, optionally Following) before you see them. Select Jev, write the judge question, and posts Jev says match are collapsed; Show once reveals one, and an archive lets you review, search and export hidden posts. A test form checks a sample post without touching your feed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nebanche/feed-sieve) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/nebanche/feed-sieve#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; Jev calls are billed to your own TypeSafe key. The optional AI-writing check uses a separate paid Pangram key. Checked 2026-12-16. |
| Jev evidence | [`extension/judges.js`](https://github.com/nebanche/feed-sieve/blob/44ead28f193747274d4be24b9eee8a090293beee/extension/judges.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [nebanche](https://github.com/nebanche). Independently curated. |
| Format | Chrome extension (Manifest V3, v0.1.0) |
| Platform and availability | Chrome (load unpacked from source; no build step). |
| Jev's role | Judge (optional): Jev answers one yes/no question per post ("yes" means hide) at an 80% default threshold. Without a key, a few narrow offline rules run instead; no other decision model is offered. |
| Requirements | Chrome and a TypeSafe key for semantic filtering (optional; offline rules work without one). |
| License | [MIT](https://github.com/nebanche/feed-sieve/blob/44ead28f193747274d4be24b9eee8a090293beee/LICENSE) |

## When to use

- You want X Home filtered by a question you write, with an archive to catch false positives.
- Mismatch: image, video or audio judgments (neither mode looks at pixels or audio), or feeds other than X Home.

## How it works

`extension/judges.js` sends the extracted post text, media type and your question to TypeSafe as one Noul question (`jev-latest`) and hides the post at or above the threshold. The offline fallback catches only common engagement prompts and video teasers and does no semantic classification. Integration evidence: [`extension/judges.js`](https://github.com/nebanche/feed-sieve/blob/44ead28f193747274d4be24b9eee8a090293beee/extension/judges.js).

## Get started

Download or clone the source, load the `extension` folder unpacked, then select Jev in Settings and paste your key.

```sh
git clone https://github.com/nebanche/feed-sieve
# chrome://extensions → Developer mode → Load unpacked → feed-sieve/extension
# Settings → Jev → paste TypeSafe key → Test a post
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Inspiration, Bouncer: [github.com/imbue-ai/bouncer](https://github.com/imbue-ai/bouncer)
- Judges and tests: [github.com/nebanche/feed-sieve/tree/44ead28f193747274d4be24b9eee8a090293beee/test](https://github.com/nebanche/feed-sieve/tree/44ead28f193747274d4be24b9eee8a090293beee/test)

## Limits and data handling

With Jev on, post text and media type go to TypeSafe; with Pangram on, eligible text goes to Pangram. Changes to X's markup or tab order can affect coverage, and posts without a recognisable permalink (including many ads) pass through. Created 2026-12-16; single maintainer.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 44ead28f1937](https://github.com/nebanche/feed-sieve/tree/44ead28f193747274d4be24b9eee8a090293beee). Inspected the README, LICENSE and `extension/judges.js` at the pinned commit; the extension was not loaded or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
