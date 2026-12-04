# 一蓑烟雨 · The Exile Road by ZXJXUN (single-file ink-wash strategy game whose subjects and armies can decide with Jev)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Single-file HTML5 Canvas game set in an ink-wash Jiangnan Hangzhou: you build, set policy and defend while subjects with personality, mood and memory make their own decisions, and armies and fog creatures adjust orders and tactics in real time. A Jev decision layer gives quick answers (local first, which the model may overturn) and a battle page shows confidence and the source of each decision. Everything runs offline by default; a settings page can connect an OpenAI-compatible endpoint or a Jev endpoint.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ZXJXUN/yi-suo-yan-yu) |
| Maintainer | [ZXJXUN](https://github.com/ZXJXUN). Independently curated. |
| Format | Single-file HTML5 game (Chinese UI) |
| Requirements | A modern browser; optionally a TypeSafe API key entered in the game's settings. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`index.html`](https://github.com/ZXJXUN/yi-suo-yan-yu/blob/5e983c1992c732551d2183192957e0d58a2602dd/index.html) at the pinned commit. |

## When to use

- Players and game developers curious about decision-model NPCs in a browser game.
- Mismatch: English-language play; the UI is Chinese.

## How it works

`index.html` contains a Jev client that, when enabled, posts to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`, confidence threshold 0.65, 2.5 s timeout); otherwise a local simulation answers. Integration evidence: [`index.html`](https://github.com/ZXJXUN/yi-suo-yan-yu/blob/5e983c1992c732551d2183192957e0d58a2602dd/index.html).

## Get started

Download `index.html` and open it in a browser, or clone the repo.

```sh
git clone https://github.com/ZXJXUN/yi-suo-yan-yu.git
# open yi-suo-yan-yu/index.html in a browser
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Full level: [github.com/ZXJXUN/yi-suo-yan-yu/blob/main/full-level.html](https://github.com/ZXJXUN/yi-suo-yan-yu/blob/main/full-level.html)

## Limits and data handling

If you enable Jev, game state is sent to TypeSafe from your browser and the key is stored in localStorage. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 5e983c1992c7](https://github.com/ZXJXUN/yi-suo-yan-yu/tree/5e983c1992c732551d2183192957e0d58a2602dd). Inspected the README, licence status (no licence file) and `index.html` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
