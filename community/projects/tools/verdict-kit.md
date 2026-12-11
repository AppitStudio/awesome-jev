# Verdict Kit by Theoklitos Bampouris (MCP server, SDK and CLI for decision models, with TypeSafe Jev as a built-in provider)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

One provider-neutral decision engine exposed three ways: an MCP server (`decision-models`), a TypeScript SDK and a `verdict` CLI. Tools cover choice, `noul` and score questions, batches, versioned templates, an advisory allow/review/block action policy for agent tool calls, confidence cascades (small model first, uncertain answers escalate) and multi-model consensus. Built-in providers are TypeSafe's hosted Jev API, Ollama System One models and OpenCode Go.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theoklitosBam7/tb-verdict-kit) |
| Maintainer | [Theoklitos Bampouris (theoklitosBam7)](https://github.com/theoklitosBam7). Independently curated. |
| Format | npm package `@theoklitosbam7/verdict-kit` (MCP server, SDK, CLI) |
| Requirements | Node.js; `TYPESAFE_API_KEY` for the TypeSafe provider (or a local Ollama / OpenCode Go subscription for the others). Set `DECISION_PROVIDER` for the default. |
| License | [MIT](https://github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/typesafe.ts`](https://github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/src/providers/typesafe.ts) at the pinned commit. |

## When to use

- Giving an MCP-capable agent typed decision tools (classify, yes/no, score, gate a risky tool call) backed by Jev.
- Mismatch: wanting a hosted service, or treating the action policy as enforcement (the README calls it advisory).

## How it works

`src/providers/typesafe.ts` sends questions to `https://api.typesafe.ai/v1/systemone` and lists available models from `/v1/models`; `src/providers/index.ts` registers TypeSafe alongside Ollama and OpenCode Go, and per-call overrides are limited to `DECISION_ALLOWED_PROVIDERS`. Integration evidence: [`src/providers/typesafe.ts`](https://github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/src/providers/typesafe.ts).

## Get started

Install the package globally and point an MCP host or the CLI at the TypeSafe provider.

```sh
npm install --global @theoklitosbam7/verdict-kit
export DECISION_PROVIDER=typesafe TYPESAFE_API_KEY=...
verdict --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (providers, MCP tools, cascades, consensus): [github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/README.md](https://github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/README.md)
- Provider registry: [github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/src/providers/index.ts](https://github.com/theoklitosBam7/tb-verdict-kit/blob/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/src/providers/index.ts)
- Tests: [github.com/theoklitosBam7/tb-verdict-kit/tree/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/test](https://github.com/theoklitosBam7/tb-verdict-kit/tree/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8/test)

## Limits and data handling

State you pass is sent to the configured provider (TypeSafe, OpenCode or local Ollama). Policies are advisory. npm version 0.1.0 on the review date.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 92e45defbf7c](https://github.com/theoklitosBam7/tb-verdict-kit/tree/92e45defbf7c5a0bec84c87cfa8e6615d84d31e8). Inspected the README, LICENSE and `src/providers/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
