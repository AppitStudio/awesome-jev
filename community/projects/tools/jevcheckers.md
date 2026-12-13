# JEV · CHECKERS by diluteoxygen (monochrome browser checkers against Jev)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A minimalist English-draughts game in the browser with mandatory captures, multi-jump chains, crowned kings, procedural audio and live telemetry. On Jev's turn a serverless function lists the legal moves and asks Jev to choose and score them. A companion to the same author's JEV · CHESS.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/diluteoxygen/JevCheckers) |
| Maintainer | [diluteoxygen](https://github.com/diluteoxygen). Independently curated. |
| Format | Web game (static HTML + Node serverless function, Vercel) |
| Requirements | Node.js for local play or a Vercel account to deploy; a TypeSafe key in `API_KEY`. |
| License | No licence file (README and package.json say MIT) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`api/move.js`](https://github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/api/move.js) at the pinned commit. |

## When to use

- A small, readable example of a turn-based game where a decision model picks from rule-checked legal moves.
- Mismatch: strong draughts play; there's no search engine behind Jev's pick.

## How it works

`api/move.js` enumerates legal moves (captures are mandatory), then posts `choice` and `score` questions with `jev-latest` to `api.typesafe.ai/v1/systemone` and returns Jev's move to the board. Integration evidence: [`api/move.js`](https://github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/api/move.js).

## Get started

Install and run locally, or deploy to Vercel with your key.

```sh
git clone https://github.com/diluteoxygen/JevCheckers.git && cd JevCheckers
npm install
API_KEY=... npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Move function: [github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/api/move.js](https://github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/api/move.js)
- Game UI: [github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/public/index.html](https://github.com/diluteoxygen/JevCheckers/blob/e0edd45417ca42175e5ea69452d2c2385d69e86e/public/index.html)

## Limits and data handling

No licence file on the reviewed commit: the README and `package.json` say MIT, but there is no LICENSE text, so reuse terms are unclear and it isn't treated as open source here. Board states and legal moves go to TypeSafe on each Jev turn. No hosted public instance was found. Last updated 2026-09-22.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit e0edd45417ca](https://github.com/diluteoxygen/JevCheckers/tree/e0edd45417ca42175e5ea69452d2c2385d69e86e). Inspected the README, the repository root (no licence file) and `api/move.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
