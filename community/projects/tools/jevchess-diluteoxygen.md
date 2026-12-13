# JEV · CHESS by diluteoxygen (monochrome browser chess against Jev, which scores candidate moves)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A minimalist browser chess game with full FIDE rules via chess.js (castling, en passant, promotion, draws), procedural audio and a live telemetry panel. On Jev's turn, a serverless function shortlists legal moves with a small opening book and material heuristics, then asks Jev to choose and score among them.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/diluteoxygen/JevChess) |
| Maintainer | [diluteoxygen](https://github.com/diluteoxygen). Independently curated. |
| Format | Web game (static HTML + Node serverless function, Vercel) |
| Requirements | Node.js for local play or a Vercel account to deploy; a TypeSafe key in `API_KEY`. |
| License | No licence file (README and package.json say MIT) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`api/move.js`](https://github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/api/move.js) at the pinned commit. |

## When to use

- A playful, inspectable demo of Jev choosing among a code-generated shortlist of moves.
- Mismatch: serious chess strength or analysis; move quality comes from heuristics plus a decision model, not a chess engine.

## How it works

`api/move.js` prepares candidate moves from the position, then posts `choice` and `score` questions with `jev-latest` to `api.typesafe.ai/v1/systemone` and returns Jev's pick and telemetry to `public/index.html`. Integration evidence: [`api/move.js`](https://github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/api/move.js).

## Get started

Install and run locally, or deploy to Vercel with your key.

```sh
git clone https://github.com/diluteoxygen/JevChess.git && cd JevChess
npm install
API_KEY=... npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Move function: [github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/api/move.js](https://github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/api/move.js)
- Game UI: [github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/public/index.html](https://github.com/diluteoxygen/JevChess/blob/558064173bcfefecacc8c3c49fdf915a8c92444d/public/index.html)

## Limits and data handling

No licence file on the reviewed commit: the README and `package.json` say MIT, but there is no LICENSE text, so reuse terms are unclear and it isn't treated as open source here. Board positions and candidate moves go to TypeSafe on each Jev turn. No hosted public instance was found. Last updated 2026-09-22.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 558064173bcf](https://github.com/diluteoxygen/JevChess/tree/558064173bcfefecacc8c3c49fdf915a8c92444d). Inspected the README, the repository root (no licence file) and `api/move.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
