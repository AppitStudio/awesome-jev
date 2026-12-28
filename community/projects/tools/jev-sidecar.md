# Jev Sidecar

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

MCP sidecar for Antigravity and Claude Code that uses TypeSafe Jev for tool, skill and subagent routing, multi-step planning, mixed Choice, Score and Noul guardrails, and verbatim context compaction.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/trinhhaox/jev-sidecar) |
| Maintainer | [trinhhaox](https://github.com/trinhhaox). Independently curated. |
| Format | TypeScript MCP server and CLI for Node.js 20+, MIT declared in package.json and README |
| Requirements | Node.js 20+; a TypeSafe or OpenRouter key for live decisions, or the offline demo provider. |
| License | **Unspecified**: no LICENSE file at the reviewed commit, though package.json and the README declare MIT. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/provider.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/provider.ts), [src/router.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/router.ts) at the pinned commit. |

## When to use

- You want coding agents to route among many tools or skills with typed Jev decisions.
- You want decision receipts for routing and compaction.

## How it works

The MCP tools jev_route, jev_plan, jev_evaluate and jev_compact send typed questions to Jev; src/provider.ts calls `https://api.typesafe.ai/v1/systemone` or the OpenRouter Decisions API. Decisions are recorded in .jev-sidecar/ and the sidecar does not execute tools itself. Integration evidence: [src/provider.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/provider.ts), [src/router.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/router.ts) at the pinned commit.

## Get started

Configure the MCP server as shown in mcp.example.json. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/README.md)
- Jev integration: [src/provider.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/provider.ts)
- Jev integration: [src/router.ts](https://github.com/trinhhaox/jev-sidecar/blob/c323b9c36e89ee1786d39ab491d08570a6416140/src/router.ts)

## Limits and data handling

No LICENSE file at the reviewed commit, although package.json and the README declare MIT, so reuse terms are not fully established. Routed context goes to TypeSafe or OpenRouter, and calls may incur charges. The README is in English and Vietnamese.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit c323b9c36e89](https://github.com/trinhhaox/jev-sidecar/tree/c323b9c36e89ee1786d39ab491d08570a6416140). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
