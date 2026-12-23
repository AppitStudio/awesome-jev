# jev-agent

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Opt-in Jev MCP server, CLI, optional native OpenCode plugin, and bundled skills for coding agents (Claude Code, OpenCode, Orca, Codex, Cursor), supporting OpenCode Go, TypeSafe, OpenRouter, Vercel AI Gateway, Laya Studio, and custom System One endpoints.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RaulLazaro/jev-agent) |
| Maintainer | [RaulLazaro](https://github.com/RaulLazaro). Submitted by the maintainer in [#4133](https://github.com/AppitStudio/awesome-jev/issues/4133). |
| Format | Node.js 20+ MCP server, CLI, optional OpenCode plugin, and bundled skills (MIT) |
| Requirements | Node.js 20+ (no core runtime dependencies); an API key for a supported provider (`TYPESAFE_API_KEY`, `OPENCODE_GO_API_KEY`, `OPENCODE_API_KEY`, `OPENROUTER_API_KEY`, `AI_GATEWAY_API_KEY`, or custom endpoint), or an existing OpenCode local auth store. |
| License | [MIT](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/LICENSE). External project keeps its own license; bundled upstream skills retain their MIT licenses in [`skills/README.md`](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/skills/README.md). |
| Disclosure | AI-assisted catalog review of maintainer submission [#4133](https://github.com/AppitStudio/awesome-jev/issues/4133); no affiliation with the maintainer. Listing is not an endorsement. Offline unit tests ran locally; live provider calls were not run on the review host. |
| Jev evidence | [`src/providers.js`](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/src/providers.js) and [`src/client.js`](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/src/client.js) at the pinned commit. |

## When to use

- You want coding agents (Claude Code, OpenCode, Orca, Codex, Cursor, or any MCP host) to call Jev explicitly on demand without installing automatic hooks, guardrails, or compaction.
- You want one user-level `~/.config/jev` configuration shared across agents, with daily call/token caps and a local JSONL usage ledger.

## How it works

`jev-agent` exposes a stdio MCP server (`jev mcp` / `jev-mcp`, tool `ask`) and CLI that batch `noul`, `choice`, and `score` questions over a caller-supplied `state` and send them to a configured System One or Decisions endpoint (`POST .../v1/systemone` or OpenRouter `/api/v1/decisions`). Credentials live in `~/.config/jev/credentials.json` (mode `0600`) with precedence stored key > provider env > OpenCode auth store, and API keys are redacted from error messages and ledger records. It also bundles three installable skills (`jev`, official `typesafe-ai`, and community `building-with-typesafe-jev`). Integration evidence: [`src/providers.js`](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/src/providers.js).

## Get started

```sh
npm install -g github:RaulLazaro/jev-agent
jev setup --provider typesafe --key-stdin
jev status
jev test
```

To install bundled skills across supported coding agents:

```sh
jev skill install --target all
```

`jev test` and MCP `ask` calls contact the configured provider over HTTPS and may incur charges (default daily caps: 500 calls and 5M input tokens). Live provider calls were not run on the review host.

## Examples and demos

- Jev provider catalog: [github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/src/providers.js](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/src/providers.js)
- Bundled skills and provenance: [github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/skills/README.md](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/skills/README.md)
- Project README: [github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/README.md](https://github.com/RaulLazaro/jev-agent/blob/c26720255675bb25cffc8db19d7365a1c2df00d1/README.md)

## Limits and data handling

Only `noul`, `choice`, and `score` questions are supported (`box`, images/assets, and `multi_choice` are not exposed yet). Only the caller-supplied `state` and questions are sent to the configured provider over HTTPS; the local JSONL ledger records metadata and estimated list costs without storing `state`. Ledger costs are estimates based on published per-token rates unless the provider returns `usage.cost`. The optional native OpenCode plugin requires `@opencode-ai/plugin` from the host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit c26720255675](https://github.com/RaulLazaro/jev-agent/tree/c26720255675bb25cffc8db19d7365a1c2df00d1) from maintainer submission [#4133](https://github.com/AppitStudio/awesome-jev/issues/4133). Inspected the README, `LICENSE`, `package.json`, `skills/README.md`, and `src/providers.js`, and ran `node --test` locally (38/38 offline tests passed). Live provider calls were not run on the review host (the submitter reported a live OpenCode Go test in #4133). Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
