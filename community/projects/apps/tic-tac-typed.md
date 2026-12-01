# Tic-Tac-Typed by jevplay.games (tic-tac-toe against Jev, where every Jev move answers a typed question and every move is on the record)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Classic three-in-a-row in one page against Jev, built around a real TypeSafe adapter, an authoritative backend, Discord sign-in and verified leaderboards. Every Jev move comes from typed Choice questions about the legal squares, including what outcome each candidate leads to under best play, and is recorded with its probabilities. Without credentials the game plays a clearly labelled perfect-play fallback. The bundled exhaustive audit measures the rules space; the README says it is not a live Jev strength benchmark.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-tic-tac-toe) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-tic-tac-toe#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-02. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-tic-tac-toe/blob/e33ec8ef5ca7d692a60f0da279494f3b6c8a27ab/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (no runtime dependencies; Cloudflare Workers + D1 or local SQLite) |
| Platform and availability | Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02. |
| Jev's role | Chooses Jev's square from the legal moves; code owns the board, legality and results. |
| Requirements | Node.js 22.16+; a TypeSafe API key for live Jev; your own Discord app for sign-in. |
| License | [MIT](https://github.com/jevplay-games/jev-tic-tac-toe/blob/e33ec8ef5ca7d692a60f0da279494f3b6c8a27ab/LICENSE) |

## When to use

- Developers who want the smallest complete example of a server-authoritative game with a Jev opponent.
- Mismatch: a hard opponent; tic-tac-toe is a solved game.

## How it works

`server/jev.js` sends the Choice questions built in `public/game/policy.js` for the legal moves to `https://api.typesafe.ai/v1/systemone` and validates the answers before applying a move. Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-tic-tac-toe/blob/e33ec8ef5ca7d692a60f0da279494f3b6c8a27ab/server/jev.js).

## Get started

Clone and start the local server; add a TypeSafe key in `.env` for live Jev.

```sh
git clone https://github.com/jevplay-games/jev-tic-tac-toe jev-tic-tac-typed && cd jev-tic-tac-typed
cp .env.example .env   # TYPESAFE_API_KEY for live Jev
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/jevplay-games/jev-tic-tac-toe#readme](https://github.com/jevplay-games/jev-tic-tac-toe#readme)

## Limits and data handling

Board state goes to TypeSafe on Jev moves. Ranked play and Discord identity need a trusted public deployment.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit e33ec8ef5ca7](https://github.com/jevplay-games/jev-tic-tac-toe/tree/e33ec8ef5ca7d692a60f0da279494f3b6c8a27ab). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
