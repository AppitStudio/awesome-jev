# Jev projects by az9713 (ViZDoom, wiki race, bullet chess, town of agents, log monitor and Claude Code / Codex hooks, with recorded replays)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A set of one-file Node demos where Jev makes each decision, reached through the Vercel AI Gateway: ViZDoom combat, a Wikipedia race, bullet chess, 50 town characters, queue sorting, log triage, a lane sim, and Claude Code / Codex hooks (skill router, diff checks, a coding reflex). GitHub Pages replays recorded runs with Jev's real answers, latency and cost.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/az9713/jev-projects) |
| Maintainer | [az9713](https://github.com/az9713). Independently curated. |
| Format | Node.js demos (no framework) + GitHub Pages replays |
| Requirements | Node.js and a Vercel AI Gateway key (`typesafe-ai/jev`); ViZDoom needs its own Python environment. Replays need nothing. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib.mjs`](https://github.com/az9713/jev-projects/blob/d16ae37a73b27775536cb77e4bd20002914d61aa/lib.mjs) at the pinned commit. |

## When to use

- You want to see Jev's per-decision latency and behaviour in games and agent hooks before building your own.
- Mismatch: production use; these are demos, and calls go through Vercel AI Gateway rather than TypeSafe directly.

## How it works

`lib.mjs` holds the shared Jev call (timing, retries on gateway 503 bursts, cost from gateway metadata) and a tiny HTTP server; each demo puts its typed questions at the top and an HTML page polls `/state` to draw the decisions. Integration evidence: [`lib.mjs`](https://github.com/az9713/jev-projects/blob/d16ae37a73b27775536cb77e4bd20002914d61aa/lib.mjs).

## Get started

Watch the replays on GitHub Pages first, then clone and run a demo with your gateway key.

```sh
git clone https://github.com/az9713/jev-projects && cd jev-projects
npm install
# set your Vercel AI Gateway key, then e.g.:
node wiki/wiki.mjs
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results page: [az9713.github.io/jev-projects/](https://az9713.github.io/jev-projects/)
- ViZDoom Level 3 replay: [az9713.github.io/jev-projects/doom/video.html](https://az9713.github.io/jev-projects/doom/video.html)
- Coding Reflex write-up: [az9713.github.io/jev-projects/coding-reflex-spec.html](https://az9713.github.io/jev-projects/coding-reflex-spec.html)

## Limits and data handling

No LICENSE file, so no reuse rights are granted. Calls go through Vercel AI Gateway with your gateway key and are billed there. Numbers on the results page are the author's own measurements (for example 41 of 50 held-out ViZDoom Level 3 seeds); the lane sim misses its own collision target. Some hooks send git diffs or Claude Code prompts to the gateway.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit d16ae37a73b2](https://github.com/az9713/jev-projects/tree/d16ae37a73b27775536cb77e4bd20002914d61aa). Inspected the README, `lib.mjs` and the project folders at the pinned commit (re-reviewed: the repository has grown well beyond the September toy demos noted earlier); nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
