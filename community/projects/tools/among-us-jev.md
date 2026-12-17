# Among Us × Jev by Miyamura80 (Among Us-style game where Jev picks every agent's moment-to-moment action)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

An Among Us-inspired game where you play against autonomous agents or watch an all-agent match, with a live observer view of each agent's reasoning. Jev chooses moment-to-moment actions from a fixed 255-action space; a separate OpenRouter model you pick plans, discusses and votes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Miyamura80/among-us-jev) |
| Maintainer | [Miyamura80](https://github.com/Miyamura80). Independently curated. |
| Format | Bun + React game (TypeScript) |
| Requirements | Bun, a TypeSafe key, and an OpenRouter key for the planning model. |
| License | [MIT](https://github.com/Miyamura80/among-us-jev/blob/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/agents/jev-client.ts`](https://github.com/Miyamura80/among-us-jev/blob/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33/src/agents/jev-client.ts) at the pinned commit. |

## When to use

- You want to watch Jev act as the fast reflex layer under a slower planning model in a multi-agent game.
- Mismatch: if you want Jev to handle the discussion or voting; that's done by the OpenRouter model.

## How it works

`src/agents/jev-client.ts` posts each action question to TypeSafe (`jev-latest`), with OpenRouter's Decisions endpoint (`~typesafe/jev-latest`) as the other route to the same model. A local fallback runs if a provider is unavailable. Integration evidence: [`src/agents/jev-client.ts`](https://github.com/Miyamura80/among-us-jev/blob/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33/src/agents/jev-client.ts).

## Get started

Install with Bun, add both keys to a local `.env`, then start the server and front end.

```sh
git clone https://github.com/Miyamura80/among-us-jev
cd among-us-jev
bun install
cd frontend && bun install && bun run dev   # http://127.0.0.1:5173
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Screenshots: [github.com/Miyamura80/among-us-jev/blob/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33/README.md#screenshots](https://github.com/Miyamura80/among-us-jev/blob/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33/README.md#screenshots)

## Limits and data handling

Game state goes to TypeSafe and to the planning model on OpenRouter, both billed to your keys. A fan-made game inspired by Among Us, not affiliated with its makers.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 8d5774c82d31](https://github.com/Miyamura80/among-us-jev/tree/8d5774c82d31ebe2d34a49dabb1e5b8105d33a33). Inspected the README, LICENSE and `src/agents/jev-client.ts` at the pinned commit; the game was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
