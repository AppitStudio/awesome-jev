# Jev Games by Anish Thite (chess, poker and blackjack in the browser against Jev, each with a JSON API for programmatic play)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Three small browser games played against Jev through OpenRouter, each with a REST/JSON API so scripts can play too. Blackjack and poker are deployed on Cloudflare Workers; chess runs locally with `chess.js` as the rules engine. Blackjack asks OpenRouter's Decisions endpoint for Jev's move; the poker Worker calls OpenRouter's `typesafe/jev-router` and falls back to a local bot when the model is unavailable.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anishthite/jev-experiments) |
| Maintainer | [Anish Thite](https://github.com/anishthite). Independently curated. |
| Format | Browser games + JSON APIs (Node.js / Cloudflare Workers) |
| Requirements | Node.js for local runs and an `OPENROUTER_API_KEY` for the Jev-powered routes. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`blackjack/worker.js`](https://github.com/anishthite/jev-experiments/blob/96ae68ce2a68f00b56727be8002be94a4ecf037e/blackjack/worker.js) at the pinned commit. |

## When to use

- Seeing how Jev handles game decisions, or scripting matches against it through the JSON APIs.
- Mismatch: strong game engines; Jev is not a chess or poker solver.

## How it works

`blackjack/worker.js` posts the hand to `https://openrouter.ai/api/alpha/decisions` with model `~typesafe/jev-latest`; `chess/server.js` defaults to `~typesafe/jev-latest` (`JEV_MODEL`), and the rules engines validate every move in code. Integration evidence: [`blackjack/worker.js`](https://github.com/anishthite/jev-experiments/blob/96ae68ce2a68f00b56727be8002be94a4ecf037e/blackjack/worker.js).

## Get started

Play the hosted blackjack or poker, or run any game locally with your OpenRouter key.

```sh
git clone https://github.com/anishthite/jev-experiments
cd jev-experiments/chess   # or poker / blackjack
npm install
export OPENROUTER_API_KEY=...
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Play blackjack: [blackjack-with-jev.anishthite.workers.dev](https://blackjack-with-jev.anishthite.workers.dev)
- Play poker: [jev-poker.anishthite.workers.dev](https://jev-poker.anishthite.workers.dev)
- Chess notes: [github.com/anishthite/jev-experiments/blob/96ae68ce2a68f00b56727be8002be94a4ecf037e/chess/implementation-notes/2026-09-28-jev-chess.html](https://github.com/anishthite/jev-experiments/blob/96ae68ce2a68f00b56727be8002be94a4ecf037e/chess/implementation-notes/2026-09-28-jev-chess.html)

## Limits and data handling

The hosted games use the author's OpenRouter key and may be rate-limited or taken down. Game state is sent to OpenRouter. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 96ae68ce2a68](https://github.com/anishthite/jev-experiments/tree/96ae68ce2a68f00b56727be8002be94a4ecf037e). Inspected the README, the repository root (no licence file) and `blackjack/worker.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
