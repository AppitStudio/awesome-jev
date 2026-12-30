# JEV Flight Lab

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

3D drone game prototype in which Jev, reached through OpenRouter, chooses whether to flap or wait.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/arauf037/jev-lab) |
| Maintainer | [arauf037](https://github.com/arauf037). Independently curated. |
| Format | Web game prototype (Next.js, TypeScript) |
| Requirements | Node.js and npm; optional OpenRouter API key for live Jev decisions. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/lib/ai/jevServer.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevServer.ts), [src/lib/ai/jevProvider.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevProvider.ts) at the pinned commit. |

## When to use

- You want a visual example of bounded real-time decisions in a game.
- You want to compare live decisions with a mock or with manual play.

## How it works

The game sends tactical state to a server route, which asks OpenRouter's Decisions API a choice question using typesafe/jev-1.13 by default. In autopilot mode Jev or a mock controls movement; in manual mode the player flies while Jev still evaluates; lab mode pauses the game to inspect one decision. The client rejects invalid actions and labels mock or fallback responses separately. Integration evidence: [src/lib/ai/jevServer.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevServer.ts), [src/lib/ai/jevProvider.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevProvider.ts) at the pinned commit.

## Get started

```sh
git clone https://github.com/arauf037/jev-lab.git
cd jev-lab
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. For live decisions, set AI_PROVIDER=jev and OPENROUTER_API_KEY in .env.local. Without an OpenRouter key the app runs in mock demo mode.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/README.md)
- Jev integration: [src/lib/ai/jevServer.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevServer.ts)
- Jev integration: [src/lib/ai/jevProvider.ts](https://github.com/arauf037/jev-lab/blob/3a5e54bf5ac319e65d9109c2d68e106157434efa/src/lib/ai/jevProvider.ts)

## Limits and data handling

A prototype without a license file. Live play sends game state to OpenRouter and may incur charges; repeated real-time decisions increase request volume. Mock decisions illustrate the interface only and are not Jev output.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 3a5e54bf5ac3](https://github.com/arauf037/jev-lab/tree/3a5e54bf5ac319e65d9109c2d68e106157434efa). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
