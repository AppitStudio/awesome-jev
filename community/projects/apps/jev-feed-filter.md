# Jev Feed Filter by Sam (Chrome extension that asks Jev which posts to show in X's For You feed and collapses the rest)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome extension plus a tiny local Node server that filters X's For You feed. Each post's text goes to Jev as one Choice question with two labels, show or hide; hidden posts collapse into a pink row with a Show post button. The included criteria favour AI, software engineering and thoughtful literature and hide clickbait, engagement bait and emotional manipulation; you rewrite the question in `server.mjs` for your own feed. Decisions are cached in Chrome, and a sample feed lets you try it without X.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gadri-07/jev-feed) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/gadri-07/jev-feed#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; Jev calls are billed to your own OpenRouter account. Checked 2026-12-02. |
| Jev evidence | [`server.mjs`](https://github.com/gadri-07/jev-feed/blob/b58d9dbe50a0dd663b926648e1bd79bf4afa65c4/server.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/techandsundry/status/2127828881256464735)). |
| Maintainer | [gadri-07](https://github.com/gadri-07) (Sam; [@techandsundry](https://x.com/techandsundry) on X). Independently curated. |
| Format | Chrome extension + Node.js local server |
| Platform and availability | Desktop Chrome (load unpacked) with a local Node server on 127.0.0.1. |
| Jev's role | Decides show or hide for every post in the For You feed. |
| Requirements | Node.js 22+; desktop Chrome; an OpenRouter API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- X users who want the For You algorithm without the slop, judged by criteria they write.
- Mismatch: a published Chrome Web Store extension; it is load-unpacked only.

## How it works

`server.mjs` posts each post's text with the show/hide Choice question to OpenRouter's `/api/alpha/decisions` with model `typesafe/jev-1.14`, and only answers requests from the extension's own origin. Integration evidence: [`server.mjs`](https://github.com/gadri-07/jev-feed/blob/b58d9dbe50a0dd663b926648e1bd79bf4afa65c4/server.mjs).

## Get started

Start the local server with your OpenRouter key, then load the extension unpacked.

```sh
git clone https://github.com/gadri-07/jev-feed && cd jev-feed
export OPENROUTER_API_KEY=...
node server.mjs
# chrome://extensions -> Developer mode -> Load unpacked -> extension/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video (X post): [x.com/techandsundry/status/2127828881256464735](https://x.com/techandsundry/status/2127828881256464735)

## Limits and data handling

Post text from your feed is sent to OpenRouter and TypeSafe. English-language feed only per the README. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit b58d9dbe50a0](https://github.com/gadri-07/jev-feed/tree/b58d9dbe50a0dd663b926648e1bd79bf4afa65c4). Inspected the README, licence status (no licence file) and `server.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
