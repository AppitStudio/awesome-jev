# jev-screen by avocadopio (a cheap pre-production check of YouTube titles and scripts against competitor videos, scored by Jev)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A small Node.js tool for YouTube creators. Point it at competitor channels in your niche: it fetches their recent videos and English subtitles, adjusts views for channel size and upload date, and asks Jev yes/no questions about each title, opening and ending. Your own title ideas then get a percentile against that reference set plus the three most similar titles, and your draft script's opening and ending are compared with what worked. Only public titles, channel names, view tiers and scores are saved; subtitle text stays in a local cache. Different project from the already listed jev-screen.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/avocadopio/jev-screen) |
| Maintainer | [avocadopio](https://github.com/avocadopio). Independently curated. |
| Format | Node.js CLI scripts |
| Requirements | Node.js 20+, yt-dlp, and an OpenRouter API key (Jev is called as `typesafe/jev-1.14`). |
| License | [MIT](https://github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`common.mjs`](https://github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/common.mjs) at the pinned commit. |

## When to use

- Faceless and small YouTube channels that want a cheap check before paying for voice-over and visuals.
- Mismatch: predicting views; it compares against a small reference set, not a trained forecast.

## How it works

`common.mjs` posts batched `noul` questions to `https://openrouter.ai/api/alpha/decisions` with model `typesafe/jev-1.14`; `build-reference.mjs` scores the competitor reference set and `screen-script.mjs` scores your titles and script against it. Integration evidence: [`common.mjs`](https://github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/common.mjs).

## Get started

Build a reference set from channel URLs, then screen your titles or script.

```sh
git clone https://github.com/avocadopio/jev-screen.git && cd jev-screen
export OPENROUTER_API_KEY=...
node build-reference.mjs --channel https://www.youtube.com/@ChannelA --channel https://www.youtube.com/@ChannelB
node screen-script.mjs --titles-only --alt "Title idea A" --alt "Title idea B"
node screen-script.mjs draft.md --title "Your Title"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Question set: [github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/core.json](https://github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/core.json)
- Script tests: [github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/screen-script.test.mjs](https://github.com/avocadopio/jev-screen/blob/30babdd44dd20218201213b66eca93e6db6e53a4/screen-script.test.mjs)

## Limits and data handling

Titles and transcript excerpts go to OpenRouter and TypeSafe. Downloading videos' subtitles with yt-dlp may conflict with YouTube's terms; use it for your own research only. Scores reflect one niche's recent videos.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 30babdd44dd2](https://github.com/avocadopio/jev-screen/tree/30babdd44dd20218201213b66eca93e6db6e53a4). Inspected the README, LICENSE and `common.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
