# Jev Solves the Cube (rubikjev) by trou (a 3D Rubik's cube playground where Jev rates your scramble and then picks the solve one move at a time)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A one-page 3D Rubik's cube game in the browser. You scramble the cube (presets up to 4,900 turns), Jev rates the result with a meme tier, a 1–5 star difficulty score and a roast, then plays the solve one judged move at a time over a server-sent event stream, with an option it can pick to hand the rest to a near-optimal solver. XP, ranks and a double-or-nothing slot round add the game layer.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/0xtrou/rubikjev) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://rubikjev.solo.engineer) |
| Pricing and access | Hosted site loads without an account (checked 2026-12-06). Self-hosting needs your own TypeSafe key and Vercel or other hosting. |
| Jev evidence | [`src/app/api/solve/route.ts`](https://github.com/0xtrou/rubikjev/blob/47e39abbc6f557f08c3eb54c6ed500547e2b1c49/src/app/api/solve/route.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [trou (0xtrou, solo.engineer)](https://github.com/0xtrou). Independently curated. |
| Format | Next.js 16 web app (React Three Fiber, Tailwind) with a server-side Jev route |
| Platform and availability | Web app (Next.js on Vercel) at rubikjev.solo.engineer; source also builds locally with pnpm. |
| Jev's role | Rates each scramble (tier choice, difficulty score, yes/no on real disorder) and chooses each next move from the legal move set, or picks the solver option. |
| Requirements | A modern browser for the hosted site; Node.js and pnpm plus a TypeSafe API key to self-host. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Anyone curious how a decision model handles a step-by-step puzzle, as a playful demo.
- Mismatch: a real speedcubing trainer; the move choices and roasts are for fun.

## How it works

`src/app/api/solve/route.ts` calls `client.systemOne` from the TypeSafe JS SDK (aliased in `package.json` as `jev-engine`) with the cube's facelet string as state and choice, score and noul questions; later turns ask a single choice question over the candidate moves, and the cube only turns for moves Jev picked. Integration evidence: [`src/app/api/solve/route.ts`](https://github.com/0xtrou/rubikjev/blob/47e39abbc6f557f08c3eb54c6ed500547e2b1c49/src/app/api/solve/route.ts).

## Get started

Play on the hosted site, or clone and run it locally with your TypeSafe key.

```sh
git clone https://github.com/0xtrou/rubikjev.git && cd rubikjev
pnpm install
echo 'JEV_ENGINE_API_KEY=<your-key>'  >> .env.local
echo 'JEV_ENGINE_BASE_URL=<endpoint>' >> .env.local
pnpm dev   # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live site: [rubikjev.solo.engineer](https://rubikjev.solo.engineer)
- Compliance notes: [github.com/0xtrou/rubikjev/blob/47e39abbc6f557f08c3eb54c6ed500547e2b1c49/COMPLIANCE.md](https://github.com/0xtrou/rubikjev/blob/47e39abbc6f557f08c3eb54c6ed500547e2b1c49/COMPLIANCE.md)

## Limits and data handling

Cube states go to TypeSafe from the server. The repository has no licence file, so reuse rights are not granted. The near-optimal solver option means not every move is Jev's own.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 47e39abbc6f5](https://github.com/0xtrou/rubikjev/tree/47e39abbc6f557f08c3eb54c6ed500547e2b1c49). Inspected the README, the repository root (no licence file) and `src/app/api/solve/route.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
