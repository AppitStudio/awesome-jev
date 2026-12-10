# Sydney Kingsford Smith ATC by sesh nalla (four LLM air-traffic controllers on live ADS-B data, woken only when Jev says traffic needs them)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A shadow air-traffic-control exercise on public data: four LLM controllers (Approach, Tower, Departure, Flow) work live ADS-B traffic at Sydney Airport, whose runways cross, while no aircraft hears them. A rules layer (System 0) reads the feed every 15 seconds and rules on every action, with database constraints so the crossing runways are never both occupied; about every 40 seconds Jev (System 1) answers one Choice question, quiet, watch or escalate, and only then do the LLM agents (System 2) run. Next.js on Vercel with Neon Postgres and the Vercel AI SDK.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nerdsane/sydney-atc-vanilla) |
| Maintainer | [sesh nalla (nerdsane)](https://github.com/nerdsane). Independently curated. |
| Format | Next.js (TypeScript) app + Postgres |
| Requirements | Node.js, a Neon/Postgres `DATABASE_URL`, `TYPESAFE_API_KEY` and `OPENAI_API_KEY`; Vercel Cron for the per-minute tick if deployed. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/nerdsane/sydney-atc-vanilla/blob/e9bce4f84c0a18d3ddaecb7f0420aec834de2d55/src/lib/jev.ts) at the pinned commit. |

## When to use

- Builders of multi-agent systems who want a cheap gate deciding when expensive agents should wake, with hard rules enforced outside the models.
- Mismatch: anything operational; it is a shadow simulation on public data, not air-traffic control.

## How it works

`src/lib/jev.ts` posts the traffic summary as `state` to `https://api.typesafe.ai/v1/systemone` (model `jev-1.13.0`) with one Choice question; a lead under 0.15 between the top two answers is downgraded to watch, and failures return `unavailable` without blocking System 0. Integration evidence: [`src/lib/jev.ts`](https://github.com/nerdsane/sydney-atc-vanilla/blob/e9bce4f84c0a18d3ddaecb7f0420aec834de2d55/src/lib/jev.ts).

## Get started

Set the three environment variables, install and run the dev server; tables are created on the first request.

```sh
git clone https://github.com/nerdsane/sydney-atc-vanilla && cd sydney-atc-vanilla
printf 'DATABASE_URL=...\nTYPESAFE_API_KEY=...\nOPENAI_API_KEY=...\n' > .env.local
npm install && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (tiers, rules, API): [github.com/nerdsane/sydney-atc-vanilla/blob/e9bce4f84c0a18d3ddaecb7f0420aec834de2d55/README.md](https://github.com/nerdsane/sydney-atc-vanilla/blob/e9bce4f84c0a18d3ddaecb7f0420aec834de2d55/README.md)

## Limits and data handling

Shadow exercise only; no aircraft is controlled. Write API routes need no sign-in (callsigns in live traffic only, 30 a minute overall). Uses Jev 1.13. No licence file, so treat it as source available. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit e9bce4f84c0a](https://github.com/nerdsane/sydney-atc-vanilla/tree/e9bce4f84c0a18d3ddaecb7f0420aec834de2d55). Inspected the README, the repository root (no licence file) and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
