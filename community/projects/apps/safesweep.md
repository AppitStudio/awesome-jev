# SafeSweep by jevplay.games (two-board minesweeper race against Jev from the same opening square, where every reveal is a bet that the square is safe)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Server-authoritative minesweeper race: you and Jev open the same coordinate on independently generated boards, and the first to reveal every safe cell wins. Jev only chooses among candidate cells the solver supplies from the public view, never hidden state, and its answer is validated against them. Beginner, intermediate and expert boards; difficulty changes deduction budgets rather than adding random mistakes. Every match produces a deterministic, hash-linked replay and verified leaderboard entries. Without a key the opponent is a labelled local heuristic.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-minesweeper) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://minesweeper.jevplay.games) |
| Pricing and access | Free hosted game at the pre-rename address minesweeper.jevplay.games (resolved on 2026-12-02); self-hosting live Jev needs your own TypeSafe key. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-minesweeper/blob/736652d2b4b0e540443b1c3cb4b00f0393e88c5c/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (no runtime dependencies; Cloudflare Workers + D1 or local SQLite) |
| Platform and availability | Hosted web game (pre-rename address minesweeper.jevplay.games; safesweep.jevplay.games not live yet when checked); also self-hosted on Node or Cloudflare Workers + D1. |
| Jev's role | Picks the next cell to reveal from the solver's candidates; code owns the boards, rules and scoring. |
| Requirements | Node.js 22.16+ to self-host; a TypeSafe API key for live Jev. |
| License | [MIT](https://github.com/jevplay-games/jev-minesweeper/blob/736652d2b4b0e540443b1c3cb4b00f0393e88c5c/LICENSE) |

## When to use

- Players who want a fair race against Jev, and developers studying how to keep hidden state away from the model.
- Mismatch: classic single-player minesweeper.

## How it works

`server/jev.js` builds the request from the public observation and the solver's candidates, posts it to `https://api.typesafe.ai/v1/systemone`, and falls back to the labelled local ranking when the budget is spent. Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-minesweeper/blob/736652d2b4b0e540443b1c3cb4b00f0393e88c5c/server/jev.js).

## Get started

Play the hosted game, or clone and start the local server.

```sh
git clone https://github.com/jevplay-games/jev-minesweeper jev-safesweep && cd jev-safesweep
npm start   # http://localhost:3000
cp .env.example .env   # TYPESAFE_API_KEY, then restart
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted game: [minesweeper.jevplay.games](https://minesweeper.jevplay.games)

## Limits and data handling

The public board view goes to TypeSafe on Jev moves. Per-match and daily Jev budgets switch the opponent to the local ranking, which is flagged.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 736652d2b4b0](https://github.com/jevplay-games/jev-minesweeper/tree/736652d2b4b0e540443b1c3cb4b00f0393e88c5c). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
