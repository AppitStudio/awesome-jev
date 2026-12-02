# MarkPerch by soloshow-labs (Chrome extension that suggests the right bookmark folder, with TypeSafe Jev as one of its providers)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome extension (English and Chinese) for saving a bookmark into the right folder of a large bookmark tree. It searches your folders by name, full path or pinyin, shows instant local picks, and streams AI recommendations with match scores and one-line reasons; you always confirm before saving. Providers include mainstream chat LLMs, local Ollama and TypeSafe Jev. In Jev mode it routes through the tree in two stages, asking a Choice question for where the page belongs and a suitability check per folder, so large libraries are never sent whole; the README reports 72% top-1 and 82% top-3 on an 822-folder library with Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/soloshow-labs/markperch-chrome-extension) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/soloshow-labs/markperch-chrome-extension#readme) (source-built; no separate product site verified). |
| Pricing and access | Free (MIT); manual bookmarking needs no key, and AI calls are billed to your own provider account. Checked 2026-12-02. |
| Jev evidence | [`src/providers/client.ts`](https://github.com/soloshow-labs/markperch-chrome-extension/blob/fee1af7f891283ab1e0a82f221108b72d8f32d97/src/providers/client.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [soloshow-labs](https://github.com/soloshow-labs). Independently curated. |
| Format | Chrome extension (WXT/TypeScript) |
| Platform and availability | Desktop Chrome (load unpacked from the release ZIP; not on the Chrome Web Store yet). |
| Jev's role | Optional provider: picks the folder and checks that it suits the page. |
| Requirements | Desktop Chrome; an API key for your chosen provider (a TypeSafe key for Jev; the optional folder-description feature needs a separate chat model in Jev mode). |
| License | [MIT](https://github.com/soloshow-labs/markperch-chrome-extension/blob/fee1af7f891283ab1e0a82f221108b72d8f32d97/LICENSE) |

## When to use

- People with deep bookmark trees who want fast, confirmed folder suggestions.
- Mismatch: bookmark sync or sharing; it only files new bookmarks.

## How it works

`src/providers/client.ts` sends Jev requests with the `typesafe-jev` protocol and `jev-latest` to the `systemone` endpoint; the folder-choice and suitability instructions are in `src/providers/jev-policy.ts`. Integration evidence: [`src/providers/client.ts`](https://github.com/soloshow-labs/markperch-chrome-extension/blob/fee1af7f891283ab1e0a82f221108b72d8f32d97/src/providers/client.ts).

## Get started

Download the release ZIP and load the extension unpacked.

```sh
# https://github.com/soloshow-labs/markperch-chrome-extension/releases
# chrome://extensions -> Developer mode -> Load unpacked -> MarkPerch/extension
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Install guide: [github.com/soloshow-labs/markperch-chrome-extension/blob/main/docs/install-guide.en.md](https://github.com/soloshow-labs/markperch-chrome-extension/blob/main/docs/install-guide.en.md)

## Limits and data handling

The page title, URL, extracted text and candidate folder paths go to the provider you pick. Accuracy figures are the author's own. Version 0.1.0.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit fee1af7f8912](https://github.com/soloshow-labs/markperch-chrome-extension/tree/fee1af7f891283ab1e0a82f221108b72d8f32d97). Inspected the README, LICENSE and `src/providers/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
