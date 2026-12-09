# Jev's Fly by Web Dev Cody (a Three.js FPV garden game where Jev steers a fly through the trees about five times a second)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A colourful Three.js FPV game: a glowing fly hunts wandering goblins in a garden and both pop into sparkles on contact. Jev flies it, answering four typed questions about five times per second (which way to turn, whether to sidestep a trunk, whether to climb or descend, and whether to dive at 30–90°) from the goblin's bearing, line of sight and the trunks ahead, while a classic pitch/roll/yaw controller only stabilises. It has chase and full-screen FPV cameras, sound, a HUD with Jev call counts and cost, and a mock mode for tuning without API calls.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/webdevcody/jevs-fly) |
| Maintainer | [Web Dev Cody](https://github.com/webdevcody). Independently curated. |
| Format | Node static server + browser game (JavaScript, Three.js) |
| Requirements | Node and npm, and a TypeSafe key (`TYPESAFE_API_KEY`; model defaults to `jev-latest`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Found via an unattributed copy (Utkarsh-sharma47/game-engine); the original repository is listed. |
| Jev evidence | [`server.js`](https://github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/server.js) at the pinned commit. |

## When to use

- Developers who want a fun, visual demo of Jev making fast, repeated control decisions in a real-time loop.
- Mismatch: production game AI; it calls a paid API several times a second while playing.

## How it works

`server.js` serves the game and proxies decision requests to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`), keeping the key server-side and estimating cost per call; `scripts/flight-test.mjs` runs headless flights with Jev or a local mock. Integration evidence: [`server.js`](https://github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/server.js).

## Get started

Install, add your TypeSafe key to `.env`, start the server and open the game.

```sh
git clone https://github.com/webdevcody/jevs-fly
cd jevs-fly && npm install
echo 'TYPESAFE_API_KEY=apikey_...' > .env
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (flight model and questions): [github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/README.md](https://github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/README.md)
- Flight test script: [github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/scripts/flight-test.mjs](https://github.com/webdevcody/jevs-fly/blob/81641b9b8f81933f62767b73ef062c1fb846338c/scripts/flight-test.mjs)

## Limits and data handling

Game state (bearings, distances, obstacles) is sent to TypeSafe about five times a second while flying, so play costs accrue; `P` pauses play and API calls. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 81641b9b8f81](https://github.com/webdevcody/jevs-fly/tree/81641b9b8f81933f62767b73ef062c1fb846338c). Inspected the README, the repository root (no licence file), `server.js` and `scripts/flight-test.mjs` at the pinned commit (identical in the copy that surfaced in the sweep); nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
