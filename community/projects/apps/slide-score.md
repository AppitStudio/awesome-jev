# Slide Score by jevplay.games (two-board 2048 duel against Jev with the same hidden spawns and every decision on the record)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Browser duel on 2048 rules: you and Jev each play your own 4×4 board and both get the same hidden tile spawns. The server owns the rules and randomness, asks Jev typed Score questions about each candidate slide, and records every decision with the candidates and probabilities for replay and analytics. Without a TypeSafe key the opponent is a clearly labelled local heuristic for practice. Discord sign-in and leaderboards need your own deployment.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-2048-arcade) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-2048-arcade#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-02. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-2048-arcade/blob/ed1b57e30a5489f7372972416d573ee0dc4716cd/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (no runtime dependencies; Cloudflare Workers + D1 or local SQLite) |
| Platform and availability | Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02. |
| Jev's role | Scores each legal slide on the server; code applies the best-scored move and the rules. |
| Requirements | Node.js 22.16+; a TypeSafe API key for live Jev; your own Discord app for sign-in. |
| License | [MIT](https://github.com/jevplay-games/jev-2048-arcade/blob/ed1b57e30a5489f7372972416d573ee0dc4716cd/LICENSE) |

## When to use

- Players and developers who want a small, inspectable game where Jev's moves are typed scores.
- Mismatch: ranked play on the local dev server; that needs a trusted deployment.

## How it works

`server/jev.js` turns every candidate slide into Score questions against fixed rubrics and posts them to `https://api.typesafe.ai/v1/systemone` (`jev-1.13.0` by default). Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-2048-arcade/blob/ed1b57e30a5489f7372972416d573ee0dc4716cd/server/jev.js).

## Get started

Clone and start the local server; add a TypeSafe key in `.env` for live Jev.

```sh
git clone https://github.com/jevplay-games/jev-2048-arcade jev-slide-score && cd jev-slide-score
npm start   # http://127.0.0.1:8787
cp .env.example .env   # TYPESAFE_API_KEY, then restart
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Deployment guide: [github.com/jevplay-games/jev-2048-arcade/blob/main/docs/DEPLOYMENT.md](https://github.com/jevplay-games/jev-2048-arcade/blob/main/docs/DEPLOYMENT.md)

## Limits and data handling

Board state goes to TypeSafe on Jev moves. Ranked play and Discord identity need a trusted public deployment.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit ed1b57e30a54](https://github.com/jevplay-games/jev-2048-arcade/tree/ed1b57e30a5489f7372972416d573ee0dc4716cd). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
