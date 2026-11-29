# Mercury Agent by Michael Stal (self-hosted agent platform with an optional Jev decision engine for routing, risk and triage)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Self-hosted, dependency-light agentic AI platform in TypeScript: CLI, web UI with a hands-free voice mode, 19 chat gateways, multi-agent workflows, persistent memory, 85 tools and an MCP client and server. An optional typed decision engine backed by Jev routes models by task class and cost, classifies prompt injection, drives the "smart" tool-approval mode, triages gateway messages and decides retries and reflection; without it, the configured LLM or a safe heuristic decides. You bring your own LLM provider (Ollama, OpenRouter, OpenAI, Anthropic and others).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ms1963/Mercury-Agent-featuring-Jev) |
| Maintainer | [Michael Stal](https://github.com/ms1963). Independently curated. |
| Format | TypeScript (Node.js 22.5+) monorepo, Docker image |
| Requirements | Node.js 22.5+ (or Docker) and one LLM provider; an OpenRouter key to enable the optional Jev engine. |
| License | [MIT](https://github.com/ms1963/Mercury-Agent-featuring-Jev/blob/bf1fb0ac9d877d603072bca99cb5614904394080/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/core/src/decision/jev.ts`](https://github.com/ms1963/Mercury-Agent-featuring-Jev/blob/bf1fb0ac9d877d603072bca99cb5614904394080/packages/core/src/decision/jev.ts) at the pinned commit. |

## When to use

- Self-hosters who want an all-in-one agent platform where routing and approval decisions can come from a typed model.
- Mismatch: a minimal Jev example; Jev is one optional part of a large platform.

## How it works

`packages/core/src/decision/jev.ts` sends typed questions to the OpenRouter Decisions API (`typesafe/jev-1.13` by default), retries 429/5xx and lets the engine fall back to the LLM provider on other errors. Integration evidence: [`packages/core/src/decision/jev.ts`](https://github.com/ms1963/Mercury-Agent-featuring-Jev/blob/bf1fb0ac9d877d603072bca99cb5614904394080/packages/core/src/decision/jev.ts).

## Get started

Build from source and run the setup wizard, or use Docker Compose; set `OPENROUTER_API_KEY` to turn on the Jev engine.

```sh
git clone https://github.com/ms1963/Mercury-Agent-featuring-Jev && cd Mercury-Agent-featuring-Jev
npm install && npm run build
node packages/cli/dist/bin.js setup && node packages/cli/dist/bin.js serve   # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Web UI guide: [github.com/ms1963/Mercury-Agent-featuring-Jev/blob/main/docs/WEB_UI.md](https://github.com/ms1963/Mercury-Agent-featuring-Jev/blob/main/docs/WEB_UI.md)

## Limits and data handling

With the Jev engine on, prompts and messages being classified go to OpenRouter/TypeSafe; the first account registered in the web UI becomes admin.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit bf1fb0ac9d87](https://github.com/ms1963/Mercury-Agent-featuring-Jev/tree/bf1fb0ac9d877d603072bca99cb5614904394080). Inspected the README, LICENSE and `packages/core/src/decision/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
