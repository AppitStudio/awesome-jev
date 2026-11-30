# Jev Dino by Jalal Hussein (seeded desert-runner game where Jev chooses JUMP or WAIT from timing snapshots)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Browser runner game with seeded, fixed-step physics. You can play it yourself for free, or watch Jev play: while the dinosaur is on the ground, Jev gets a timing snapshot at most every 300 ms (time until the cactus overlaps, aligns and clears, minus the last round trip) and chooses JUMP or WAIT. Runs are capped at 4 to 128 decisions, levels speed up every three clears, and the same course can be replayed. Live runs go through a Supabase Edge Function that holds the key and need a 24-hour operator pass, so visitors to the public page can only play manually.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jalalhussein1982/jev-dino) |
| Maintainer | [Jalal Hussein](https://github.com/jalalhussein1982). Independently curated. |
| Format | TypeScript web game with a Supabase Edge Function |
| Requirements | Node 22.12+ or 24; for live Jev runs your own Supabase project with a TypeSafe API key in Edge Function secrets. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`supabase/functions/jev-decision/index.ts`](https://github.com/jalalhussein1982/jev-dino/blob/0a26a7888bcae91473d08f61ac4f4496ae55c491/supabase/functions/jev-decision/index.ts) at the pinned commit. |

## When to use

- Developers curious how Jev handles a real-time control loop with latency, or wanting a demo for talks.
- Mismatch: competitive game AI; decisions are rate-limited and capped per run.

## How it works

`supabase/functions/jev-decision/index.ts` builds the System One request with the snapshot as state and a JUMP/WAIT Choice, calls TypeSafe with the server-side key (default model `jev-1.14.0`), and returns the action. Integration evidence: [`supabase/functions/jev-decision/index.ts`](https://github.com/jalalhussein1982/jev-dino/blob/0a26a7888bcae91473d08f61ac4f4496ae55c491/supabase/functions/jev-decision/index.ts).

## Get started

Run locally for manual play; set up your own Supabase project to let Jev play.

```sh
git clone https://github.com/jalalhussein1982/jev-dino && cd jev-dino
npm ci
cp .env.example .env.local
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Play the public demo: [jev-dino-five.vercel.app](https://jev-dino-five.vercel.app)

## Limits and data handling

Game snapshots are sent to TypeSafe on live runs. The public demo allows manual play only without an operator pass. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 0a26a7888bca](https://github.com/jalalhussein1982/jev-dino/tree/0a26a7888bcae91473d08f61ac4f4496ae55c491). Inspected the README, licence status (no licence file) and `supabase/functions/jev-decision/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
