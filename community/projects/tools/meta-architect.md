# Meta-Architect by JustineDevs (quality gates for AI coding agents, where Jev picks the next eligible stage in the autonomous Maestro loop)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A workflow layer for Codex, Claude Code and other coding agents that makes them pass gated stages in order: design, evidence, logic, security, experience and build, each locked until the one before passes. Its Maestro manager reads the project's `.ma/` state, asks Jev to choose the single next eligible action, runs the owning lane, records evidence and repeats. Without TypeSafe credentials it falls back to a bounded local policy, and it stops for destructive operations, deployments and approval gates. It ships as an npm CLI (`ma`), MCP server and agent skills.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JustineDevs/meta-architect) |
| Maintainer | [JustineDevs](https://github.com/JustineDevs). Independently curated. |
| Format | Node.js CLI (`@jstn-sdk/ma` on npm) with MCP server and agent skills |
| Requirements | Node.js 20+; a TypeSafe API key for autonomous Maestro routing (optional, with a local fallback policy). |
| License | [MIT](https://github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/runtime/maestro-decision-provider.js`](https://github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/src/runtime/maestro-decision-provider.js) at the pinned commit. |

## When to use

- Developers who want coding agents to prove design, security and build stages before moving on, with a decision model choosing the next step.
- Mismatch: quick one-off edits; the gated workflow adds structure and overhead.

## How it works

`src/runtime/maestro-decision-provider.js` posts the redacted workflow state with one `choice` question (`maestro_lane`) over the eligible actions to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`, 10-second timeout) and validates that the answer is one of the candidates before dispatching it. Integration evidence: [`src/runtime/maestro-decision-provider.js`](https://github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/src/runtime/maestro-decision-provider.js).

## Get started

Install the CLI globally, store your TypeSafe key, run setup, then give Maestro a goal inside your coding agent.

```sh
npm install --global @jstn-sdk/ma@latest
ma auth typesafe     # stores the key owner-only
ma setup
ma auth typesafe --status
# then in your coding agent: $maestro Build a multi-tenant analytics API with authentication and tests.
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo notes: [github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/DEMO.md](https://github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/DEMO.md)
- Live regression record: [github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/docs/qa/live-regression-0.15.1.json](https://github.com/JustineDevs/meta-architect/blob/ffb4ccb7a089741ca6e413f6c9eab8a870f72612/docs/qa/live-regression-0.15.1.json)

## Limits and data handling

Redacted workflow state and candidate actions go to TypeSafe when the key is set. Loading the `$maestro` skill alone doesn't call Jev; the README asks you to check the local receipt. A large project with many skills and docs.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit ffb4ccb7a089](https://github.com/JustineDevs/meta-architect/tree/ffb4ccb7a089741ca6e413f6c9eab8a870f72612). Inspected the README, LICENSE and `src/runtime/maestro-decision-provider.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
