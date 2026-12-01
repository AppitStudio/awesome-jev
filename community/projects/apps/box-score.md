# Box Score by jevplay.games (Dots and Boxes against a server-side Jev opponent, with deterministic replays and a stat sheet for every move)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Classic Dots and Boxes on a 4×4 board in one page against Jev. On Jev's turns the server lists the admissible edges and Jev picks one with a Choice question; each match keeps a deterministic replay, hash-linked evidence for every decision and exports of the box score. Without a key the game runs in clearly labelled local-practice mode, and Discord sign-in needs your own Discord application.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-dots-and-boxes) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-dots-and-boxes#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-02. |
| Jev evidence | [`src/jev.js`](https://github.com/jevplay-games/jev-dots-and-boxes/blob/02277a270cfe9029828e81df3cbe523a96c44d9c/src/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (no runtime dependencies; Cloudflare Workers + D1 or local SQLite) |
| Platform and availability | Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02. |
| Jev's role | Chooses Jev's edge from the server's admissible list; code enforces captures, extra moves and scoring. |
| Requirements | Node.js 22.13+; a TypeSafe API key for live Jev; your own Discord app for sign-in. |
| License | [MIT](https://github.com/jevplay-games/jev-dots-and-boxes/blob/02277a270cfe9029828e81df3cbe523a96c44d9c/LICENSE) |

## When to use

- Players and developers who want to inspect every move a decision model makes in a simple game.
- Mismatch: ranked play on the local dev server; that needs a trusted deployment.

## How it works

`src/jev.js` posts the board and the admissible edges as one Choice question to `https://api.typesafe.ai/v1/systemone` and validates that the answer is one of them. Integration evidence: [`src/jev.js`](https://github.com/jevplay-games/jev-dots-and-boxes/blob/02277a270cfe9029828e81df3cbe523a96c44d9c/src/jev.js).

## Get started

Clone and start the local server; add a TypeSafe key in `.env` for live Jev.

```sh
git clone https://github.com/jevplay-games/jev-dots-and-boxes jev-box-score && cd jev-box-score
npm start   # http://127.0.0.1:8787
cp .env.example .env   # TYPESAFE_API_KEY, then restart
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Deployment guide: [github.com/jevplay-games/jev-dots-and-boxes/blob/main/docs/DEPLOYMENT.md](https://github.com/jevplay-games/jev-dots-and-boxes/blob/main/docs/DEPLOYMENT.md)

## Limits and data handling

Board state goes to TypeSafe on Jev moves. Ranked play and Discord identity need a trusted public deployment.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 02277a270cfe](https://github.com/jevplay-games/jev-dots-and-boxes/tree/02277a270cfe9029828e81df3cbe523a96c44d9c). Inspected the README, LICENSE and `src/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
