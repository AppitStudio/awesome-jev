# VocabBoost by Ömer Faruk Kavlak (Chrome extension that explains a subtitle word in its line without leaving the video; Jev picks the sense)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome extension for learning words from films and videos: press a shortcut, the video pauses, the subtitle words become clickable, and clicking one shows the meaning it has in that line with an example. A small built-in model picks the WordNet sense offline; with your own key, Jev picks the sense instead (82.4% on the author's 51 held-out lines, versus 64.7% offline), or Claude or OpenAI write an explanation and translation. Looked-up words go into a local, searchable log linked back to the moment in the video.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/farukkavlak/vocabboost) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/farukkavlak/vocabboost#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build (load unpacked in Chrome); the built-in model is offline and free, the Jev, Claude and OpenAI modes need your own key. Checked 2026-11-30. |
| Jev evidence | [`extension/src/lookup/jev.ts`](https://github.com/farukkavlak/vocabboost/blob/1b09942b2e996a8487f4f0691ca6839278b0e13a/extension/src/lookup/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Ömer Faruk Kavlak](https://github.com/farukkavlak). Independently curated. |
| Format | TypeScript Chrome extension |
| Platform and availability | Chrome extension (load unpacked from source). |
| Jev's role | Jev picks the WordNet sense a word has in its subtitle line; it writes no explanation. |
| Requirements | Chrome and Node.js to build; a TypeSafe key for the Jev mode (optional). |
| License | [MIT](https://github.com/farukkavlak/vocabboost/blob/1b09942b2e996a8487f4f0691ca6839278b0e13a/LICENSE) |

## When to use

- Language learners watching subtitled videos who want in-context meanings.
- Mismatch: translation without your own Claude or OpenAI key; Jev only picks senses.

## How it works

`extension/src/lookup/jev.ts` sends the subtitle line and the word's WordNet senses as options to `https://api.typesafe.ai/v1/systemone` with `jev-latest`, from the background worker. Integration evidence: [`extension/src/lookup/jev.ts`](https://github.com/farukkavlak/vocabboost/blob/1b09942b2e996a8487f4f0691ca6839278b0e13a/extension/src/lookup/jev.ts).

## Get started

Build the extension, then load `extension/dist` unpacked in Chrome.

```sh
git clone https://github.com/farukkavlak/vocabboost && cd vocabboost
npm install && npm run build
# chrome://extensions > Developer mode > Load unpacked > extension/dist
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Flow demo: [github.com/farukkavlak/vocabboost/blob/main/docs/flow.gif](https://github.com/farukkavlak/vocabboost/blob/main/docs/flow.gif)

## Limits and data handling

With the Jev mode on, the subtitle line and candidate senses go to TypeSafe; keys stay in Chrome's local storage and the word log stays on your machine.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 1b09942b2e99](https://github.com/farukkavlak/vocabboost/tree/1b09942b2e996a8487f4f0691ca6839278b0e13a). Inspected the README, LICENSE and `extension/src/lookup/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
