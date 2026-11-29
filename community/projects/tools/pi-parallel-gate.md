# pi-parallel-gate by Shikai Zhong (pi extension that checks whether subtasks are safe to run in parallel before subagents fan out)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Extension for the pi coding agent that answers one question before the agent dispatches parallel subagents: are these subtasks safe to run at the same time? Deterministic checks on overlapping read/write globs and shared side effects run first, then Jev answers one yes/no question per remaining pair, code turns the probabilities into hard, soft or no dependency edges and layers the tasks, and a final whole-layer check catches conflicts that pairwise questions miss. It fails closed: missing keys, outages or malformed answers never produce a "safe" verdict.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shikaizhong-design/pi-parallel-gate) |
| Maintainer | [Shikai Zhong](https://github.com/shikaizhong-design). Independently curated. |
| Format | pi extension (TypeScript) |
| Requirements | The pi coding agent; a TypeSafe API key for the Jev layer (deterministic checks run without one). |
| License | [MIT](https://github.com/shikaizhong-design/pi-parallel-gate/blob/e3c1a7e97aef0a8c119272d9563f38cb068ae3b2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/shikaizhong-design/pi-parallel-gate/blob/e3c1a7e97aef0a8c119272d9563f38cb068ae3b2/src/jev.ts) at the pinned commit. |

## When to use

- pi users whose agents fan out writing subagents and hit overwritten files or merge conflicts.
- Mismatch: agents other than pi without adapting the tool.

## How it works

`src/jev.ts` sends Noul questions to `https://api.typesafe.ai/v1/systemone` with `jev-latest` and validates the returned probabilities before they are used. Integration evidence: [`src/jev.ts`](https://github.com/shikaizhong-design/pi-parallel-gate/blob/e3c1a7e97aef0a8c119272d9563f38cb068ae3b2/src/jev.ts).

## Get started

Install the extension into pi and set your key.

```sh
git clone https://github.com/shikaizhong-design/pi-parallel-gate
pi install ./pi-parallel-gate
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README task-graph contract: [github.com/shikaizhong-design/pi-parallel-gate#tool-contract](https://github.com/shikaizhong-design/pi-parallel-gate#tool-contract)

## Limits and data handling

Subtask titles, details and file globs are sent to TypeSafe for the pairwise checks.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit e3c1a7e97aef](https://github.com/shikaizhong-design/pi-parallel-gate/tree/e3c1a7e97aef0a8c119272d9563f38cb068ae3b2). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
