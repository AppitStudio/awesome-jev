# Jev Explorer by amuldowney (goal-directed website exploration where Jev picks the next control, with screenshot and HTML evidence)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A Node/Playwright CLI that turns an exploration brief into a static contact sheet and a graph of Chromium screens: at each new state Jev chooses which control to try next for the brief's objectives, and every run keeps screenshots, HTML captures, a `graph.json` and a `decisions.jsonl`. An offline Pi skill reviews finished runs. No licence file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/amuldowney/jev-explorer) |
| Maintainer | [amuldowney](https://github.com/amuldowney). Independently curated. |
| Format | Node.js (TypeScript) CLI + Pi review skill |
| Requirements | Node 22.18+, Playwright Chromium, a TypeSafe API key, and a private `JEV_RUNS_DIR` output folder. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`navigator.ts`](https://github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/navigator.ts) at the pinned commit. |

## When to use

- Reviewing what a site's screens look like across viewports for a stated goal, with a browsable evidence trail of why each click was chosen.
- Mismatch: logins, forms or any site where a click could change real data; it is read-only exploration, and its coverage and value are model judgements, not proof.

## How it works

`navigator.ts` uses `TypeSafeClient` from `@typesafe-ai/sdk` with `choice`, `noul` and `score` questions over the brief, page title, a shortened accessibility snapshot and the candidate controls; the explorer replays clicks to reach sibling branches and stops a branch when the screen changes under it. Each new state and each reconsidered branch costs one Jev call (at most four times the state limit). Integration evidence: [`navigator.ts`](https://github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/navigator.ts).

## Get started

Install, then run the built-in demo against a local sample site or point it at an authorised read-only site.

```sh
git clone https://github.com/amuldowney/jev-explorer.git && cd jev-explorer
npm ci && npx playwright install chromium --only-shell
export JEV_RUNS_DIR="$HOME/jev-runs" TYPESAFE_API_KEY=...
npm start -- --demo --viewport desktop,mobile --max-states 6
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Navigator (Jev questions): [github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/navigator.ts](https://github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/navigator.ts)
- Explorer loop: [github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/explorer.ts](https://github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/explorer.ts)
- Pi review skill: [github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/skills/jev-explorer/SKILL.md](https://github.com/amuldowney/jev-explorer/blob/f967e36b818f7c720c59904324981ce9486b2396/skills/jev-explorer/SKILL.md)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). TypeSafe receives the brief, screen titles, a shortened accessibility snapshot, control labels and recent navigation history, which can contain private content. Screenshots and HTML stay in the run folder with no automatic deletion. Request filtering (same-origin GETs, no service workers or WebSockets) is not a sandbox. Version 0.1.0, created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit f967e36b818f](https://github.com/amuldowney/jev-explorer/tree/f967e36b818f7c720c59904324981ce9486b2396). Inspected the README, the repository root (no licence file) and `navigator.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
