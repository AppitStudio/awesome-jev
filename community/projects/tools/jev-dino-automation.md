# Jev Dino Automation by Anil Kumar (Playwright agent that plays Chrome's Dino game; Jev picks jump, duck or wait for every obstacle)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Plays Chrome's `chrome://dino` with Playwright: for every obstacle the agent sends the game state to Jev, which picks `JUMP`, `DUCK` or `WAIT` with probabilities, and a rule-based fallback covers when Jev is late, unsure or down. A side panel logs the state sent, Jev's answer and response time, and which side decided; the README demo passes a score of 10,000.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Anil567849/jev-dino-automation) |
| Maintainer | [Anil Kumar](https://github.com/Anil567849). Independently curated. |
| Format | TypeScript (Node.js 22+) + Playwright |
| Requirements | Node.js 22+, Google Chrome and a TypeSafe API key (`JEV_API_KEY`); a rules-only mode needs no key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/jevClient.ts`](https://github.com/Anil567849/jev-dino-automation/blob/2bc0787ca909da5d4160657e2ccc64af9351e217/src/jev/jevClient.ts) at the pinned commit. |

## When to use

- Developers wanting a small, visual example of real-time Jev decisions with a fallback.
- Mismatch: serious game AI benchmarks; it is a single-game demo.

## How it works

`src/jev/jevClient.ts` calls TypeSafe's System One API through the official `@typesafe-ai/sdk` with one Choice question per obstacle and hands low-confidence or late answers to the fallback rules. Integration evidence: [`src/jev/jevClient.ts`](https://github.com/Anil567849/jev-dino-automation/blob/2bc0787ca909da5d4160657e2ccc64af9351e217/src/jev/jevClient.ts).

## Get started

Install, add your key to `.env`, run the smoke check, then start the game.

```sh
git clone https://github.com/Anil567849/jev-dino-automation && cd jev-dino-automation
npm install && cp .env.example .env   # set JEV_API_KEY
npm run jev:smoke && npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video: [github.com/Anil567849/jev-dino-automation/blob/main/docs/demo.mp4](https://github.com/Anil567849/jev-dino-automation/blob/main/docs/demo.mp4)

## Limits and data handling

Every obstacle triggers a Jev request, so a long game makes many calls. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 2bc0787ca909](https://github.com/Anil567849/jev-dino-automation/tree/2bc0787ca909da5d4160657e2ccc64af9351e217). Inspected the README, licence status (no licence file) and `src/jev/jevClient.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
