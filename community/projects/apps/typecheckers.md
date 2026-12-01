# Typecheckers by jevplay.games (American checkers against Jev, where every Jev move is a typed choice you can inspect, replay and verify)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Single-page American checkers game. The server generates the legal moves and Jev picks one as a typed choice, so its moves can be inspected, replayed and checked; leaderboards are verified and match analytics can be exported. The default opponent is a local search engine that is labelled as practice and never enters an official leaderboard.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-checkers-analytics) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-checkers-analytics#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-01. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-checkers-analytics/blob/afcfbbf6b5735dd85539484484f8a85e5bfb56dd/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (Cloudflare Workers + D1/SQLite) |
| Platform and availability | Self-hosted web app: local Node dev server on 127.0.0.1:8787 or a Cloudflare Worker deployment; the README's hosted address did not resolve when checked on 2026-12-01. |
| Jev's role | Picks Jev's move from the server's list of legal moves; code enforces the rules and multi-jump captures. |
| Requirements | Node.js 22.16+; a TypeSafe API key for real Jev play. |
| License | [MIT](https://github.com/jevplay-games/jev-checkers-analytics/blob/afcfbbf6b5735dd85539484484f8a85e5bfb56dd/LICENSE) |

## When to use

- Players and developers who want a checkers opponent whose every move is a typed, auditable choice.
- Mismatch: a strong checkers engine; Jev picks from legal moves without search.

## How it works

`server/jev.js` sends the board and the legal move list to `https://api.typesafe.ai/v1/systemone` and maps Jev's choice back to a validated move. Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-checkers-analytics/blob/afcfbbf6b5735dd85539484484f8a85e5bfb56dd/server/jev.js).

## Get started

Clone and start the local server; no `npm install` is needed for local play.

```sh
git clone https://github.com/jevplay-games/jev-checkers-analytics jev-typecheckers && cd jev-typecheckers
npm start   # http://127.0.0.1:8787
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Analytics and exports (README): [github.com/jevplay-games/jev-checkers-analytics#analytics-and-exports](https://github.com/jevplay-games/jev-checkers-analytics#analytics-and-exports)

## Limits and data handling

Board state goes to TypeSafe on Jev turns. The dev server is not a hardened internet-facing server.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit afcfbbf6b573](https://github.com/jevplay-games/jev-checkers-analytics/tree/afcfbbf6b5735dd85539484484f8a85e5bfb56dd). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
