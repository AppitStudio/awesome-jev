# omp-jev-router by jerryfane (quota-aware Opus vs Gemini subagent router for oh-my-pi and other agent loops, scored by Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Routes each coding-agent subtask to Claude Opus or Gemini: Jev scores how likely a task needs Opus, and the threshold rises smoothly from 0.50 to 0.85 as your Opus quota headroom shrinks, with hard short-circuits when a quota is exhausted. Ships as a standalone TypeScript library with no runtime dependencies (for Claude Code wrappers, Codex runners or custom loops) and as a thin oh-my-pi (omp) plugin that rewrites flat and batched `task` calls while respecting explicit model overrides. Different project from the listed omp jev-router by Daniel Morris.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jerryfane/omp-jev-router) |
| Maintainer | [jerryfane](https://github.com/jerryfane). Independently curated. |
| Format | TypeScript library + oh-my-pi plugin (Node 18+ or Bun) |
| Requirements | Node.js 18+ or Bun; a TypeSafe API key or an OpenRouter key. |
| License | [MIT](https://github.com/jerryfane/omp-jev-router/blob/98bfdd3daf616a429af845ac7ae833d0b9f64ae6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev-client.ts`](https://github.com/jerryfane/omp-jev-router/blob/98bfdd3daf616a429af845ac7ae833d0b9f64ae6/src/jev-client.ts) at the pinned commit. |

## When to use

- omp or custom agent-loop users splitting work between Opus and Gemini under quota limits.
- Mismatch: routing to other model families; it is strictly Opus vs Gemini.

## How it works

`src/jev-client.ts` calls `POST https://api.typesafe.ai/v1/systemone` with `jev-latest`, or OpenRouter's `~typesafe/jev-latest`, and returns `P(needs_opus)` for each task. Integration evidence: [`src/jev-client.ts`](https://github.com/jerryfane/omp-jev-router/blob/98bfdd3daf616a429af845ac7ae833d0b9f64ae6/src/jev-client.ts).

## Get started

Install as an omp plugin from GitHub, or import the library into your own loop.

```sh
omp plugin install github:jerryfane/omp-jev-router
# or: npm install github:jerryfane/omp-jev-router
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README usage and batch routing: [github.com/jerryfane/omp-jev-router#readme](https://github.com/jerryfane/omp-jev-router#readme)

## Limits and data handling

Task descriptions are sent to TypeSafe or OpenRouter for scoring; the optional quota provider reads omp's local SQLite database read-only.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 98bfdd3daf61](https://github.com/jerryfane/omp-jev-router/tree/98bfdd3daf616a429af845ac7ae833d0b9f64ae6). Inspected the README, LICENSE and `src/jev-client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
