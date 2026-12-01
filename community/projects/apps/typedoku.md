# Typedoku by jevplay.games (Sudoku race against Jev on separate boards, where every digit Jev places is a typed choice with validated evidence)

[All projects](../README.md) · [Web apps](README.md#web-apps)

You and Jev get the same Sudoku on separate boards under a server-owned clock, and the first correct completion wins. On each move the server lists candidate actions with their deduction technique and features, and Jev picks one with a Choice question; every placed digit comes with the evidence that justified it, and an analytics workbench lets you inspect the race. Without a TypeSafe key the opponent is prominently labelled Local heuristic and every game is practice.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-sudoku-analytics) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-sudoku-analytics#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-02. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-sudoku-analytics/blob/fb4751e8d2eb6b2e479d91259cc2fbb2863d0cf2/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (the Cloudflare Worker runs locally behind a small Node adapter) |
| Platform and availability | Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02. |
| Jev's role | Chooses the next placement or deduction from the server's certified candidates; code checks every move. |
| Requirements | Node.js 22.16+; a TypeSafe API key for live Jev; your own Discord app for sign-in. |
| License | [MIT](https://github.com/jevplay-games/jev-sudoku-analytics/blob/fb4751e8d2eb6b2e479d91259cc2fbb2863d0cf2/LICENSE) |

## When to use

- Players and developers who want to watch a decision model solve step by step with evidence.
- Mismatch: ranked play on the local dev server; that needs a trusted deployment.

## How it works

`server/jev.js` posts the board and the candidate actions as a `next_action` Choice question to `https://api.typesafe.ai/v1/systemone` and validates the pick. Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-sudoku-analytics/blob/fb4751e8d2eb6b2e479d91259cc2fbb2863d0cf2/server/jev.js).

## Get started

Clone and start the local server; add a TypeSafe key in `.env` for live Jev.

```sh
git clone https://github.com/jevplay-games/jev-sudoku-analytics jev-typedoku && cd jev-typedoku
cp .env.example .env   # optional TYPESAFE_API_KEY
npm start   # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/jevplay-games/jev-sudoku-analytics#readme](https://github.com/jevplay-games/jev-sudoku-analytics#readme)

## Limits and data handling

Board state goes to TypeSafe on Jev moves. Ranked play and Discord identity need a trusted public deployment.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit fb4751e8d2eb](https://github.com/jevplay-games/jev-sudoku-analytics/tree/fb4751e8d2eb6b2e479d91259cc2fbb2863d0cf2). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
