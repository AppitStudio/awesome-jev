# carryforward by Dharun Prasanth (an MCP server that keeps a per-project ledger and has Jev pick which entries matter for the next task)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An MCP server and CLI (npm `carryforward`) with two tools: `record` saves a constraint, decision, measurement or correction the moment it happens, and `recall` brings the ledger back at the start of a task. Constraints and corrections are always returned in full; for every other entry Jev answers one yes/no question (would not knowing this cause wrong or repeated work on the task starting now?), and the probability decides whether you see the full entry, one line, or nothing. Nothing is summarised or deleted, and without a key `recall` returns the whole list unscored. A Claude Code `SessionStart` hook example loads it automatically.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dharun-cohere/jev-carryforward) |
| Maintainer | [Dharun Prasanth](https://github.com/dharun-cohere). Independently curated. |
| Format | MCP server + CLI (TypeScript, npm) |
| Requirements | Node.js 22 or newer and a Vercel AI Gateway key (`AI_GATEWAY_API_KEY`) for Jev scoring; works unscored without one. |
| License | [MIT](https://github.com/dharun-cohere/jev-carryforward/blob/ef2d2f11d163ef3a4adb726617f335158b7c24be/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/gateway.ts`](https://github.com/dharun-cohere/jev-carryforward/blob/ef2d2f11d163ef3a4adb726617f335158b7c24be/src/gateway.ts) at the pinned commit. |

## When to use

- Coding-agent users who lose decisions, measurements and rules when a session ends or is compacted.
- Mismatch: teams wanting a shared memory service; it is a per-project local file.

## How it works

`src/gateway.ts` calls the AI SDK's `experimental_evaluate` with model `typesafe-ai/jev` through the Vercel AI Gateway, sending boolean questions keyed by ledger entry; `src/recall.ts` applies the exported 0.60 / 0.30 cut-offs. Other scorers can be plugged in through the `Asker` interface. Integration evidence: [`src/gateway.ts`](https://github.com/dharun-cohere/jev-carryforward/blob/ef2d2f11d163ef3a4adb726617f335158b7c24be/src/gateway.ts).

## Get started

Add it to Claude Code (or any MCP client) with npx and your AI Gateway key.

```sh
claude mcp add carryforward -e AI_GATEWAY_API_KEY=$AI_GATEWAY_API_KEY -- npx -y carryforward
# optional: load rules at session start
npx -y carryforward recall --quiet
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Eval suite: [github.com/dharun-cohere/jev-carryforward/tree/ef2d2f11d163ef3a4adb726617f335158b7c24be/evals](https://github.com/dharun-cohere/jev-carryforward/tree/ef2d2f11d163ef3a4adb726617f335158b7c24be/evals)
- Recall logic: [github.com/dharun-cohere/jev-carryforward/blob/ef2d2f11d163ef3a4adb726617f335158b7c24be/src/recall.ts](https://github.com/dharun-cohere/jev-carryforward/blob/ef2d2f11d163ef3a4adb726617f335158b7c24be/src/recall.ts)
- npm package: [www.npmjs.com/package/carryforward](https://www.npmjs.com/package/carryforward)

## Limits and data handling

Ledger entries and the task text are sent to Jev through the Vercel AI Gateway when recalling (the README cites the gateway's zero-retention terms). The ledger is stored as a local file per project. Eval-suite figures in the README are the maintainer's own.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit ef2d2f11d163](https://github.com/dharun-cohere/jev-carryforward/tree/ef2d2f11d163ef3a4adb726617f335158b7c24be). Inspected the README, LICENSE and `src/gateway.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
