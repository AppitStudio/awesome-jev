# opencode-jev-router (holgergp)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Demo OpenCode router agent that asks Jev (`jev-1.16` via OpenCode Zen) which model should handle a task, prints the probabilities, then delegates to a subagent.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/holgergp/opencode-jev-router) |
| Maintainer | [holgergp](https://github.com/holgergp). Independently curated. |
| Format | OpenCode router agent and plugin (TypeScript, MIT) |
| Requirements | OpenCode, Node.js, and OpenCode Zen credits (Jev `jev-1.16`). |
| License | [MIT](https://github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`.opencode/jev-route/route.ts`](https://github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/.opencode/jev-route/route.ts) at the pinned commit. |

## When to use

- You want to see Jev used as a model router inside OpenCode, with the decision and probabilities printed before delegation.
- You are preparing a talk or experiment on Jev-based routing and want a small, readable reference.

## How it works

A `router` agent calls `route.ts`, which asks Jev (`/v1/systemone` through OpenCode Zen) which of three subagents should take the task, shows the probabilities, then delegates. Integration evidence: [`.opencode/jev-route/route.ts`](https://github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/.opencode/jev-route/route.ts).

## Get started

Clone the repository, install the plugin dependencies under `.opencode/`, and open the project in OpenCode with Zen credits available.

```sh
git clone https://github.com/holgergp/opencode-jev-router.git
cd opencode-jev-router/.opencode
npm install
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/.opencode/jev-route/route.ts](https://github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/.opencode/jev-route/route.ts)
- Project README: [github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/README.md](https://github.com/holgergp/opencode-jev-router/blob/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e/README.md)

## Limits and data handling

The README labels it strictly demo software: no benchmarks, no tuned thresholds, no support, and it may break with OpenCode or Jev changes. Each routed task spends real OpenCode Zen credits.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 7ac8c1d02c51](https://github.com/holgergp/opencode-jev-router/tree/7ac8c1d02c51f54c114a1f3ff98f46b9451f180e). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
