# jev-mcp by Nikita Tsyganov (two MCP stdio servers: one for TypeSafe Jev typed judgments, one for a local Laya-MLX model)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Two separate MCP stdio servers. The `jev` server exposes TypeSafe Jev as tools for asking batches of typed questions, single yes/no, choice or score questions, listing models, and advisory browser-action decisions that the caller executes and verifies. The `laya` server runs the open Laya-MLX model locally for general questions and bookmark tagging. The caller picks the provider per request; there is no automatic routing or fallback. Its bookmark-tagging write-up reports Jev at 94.5% and local Laya at 74.75% on a 400-case synthetic set; the README calls these historical measurements and notes the local profiles failed qualification.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nik1tsyganov/jev-mcp) |
| Maintainer | [Nikita Tsyganov](https://github.com/nik1tsyganov). Independently curated. |
| Format | Node.js MCP stdio servers (plus Python helper tools) |
| Requirements | Node.js 20+; a TypeSafe API key for the `jev` server; an Apple-silicon Mac for Laya-MLX. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.js`](https://github.com/nik1tsyganov/jev-mcp/blob/a7a460d944c8200c5f0646dcc59226ab9c257b38/src/client.js) at the pinned commit. |

## When to use

- Agent users who want Jev typed judgments as MCP tools, with an optional fully local model alongside.
- Mismatch: automatic local-first routing; the provider is always chosen explicitly.

## How it works

`src/client.js` posts `state` and typed `questions` to TypeSafe's `/v1/systemone` for the `jev` server tools; `src/server.js` registers them over MCP stdio. Integration evidence: [`src/client.js`](https://github.com/nik1tsyganov/jev-mcp/blob/a7a460d944c8200c5f0646dcc59226ab9c257b38/src/client.js).

## Get started

Install dependencies, then register both servers with your agent using the included script.

```sh
git clone https://github.com/nik1tsyganov/jev-mcp && cd jev-mcp
npm install
export TYPESAFE_API_KEY=...
scripts/install-typesafe-jev.sh   # registers jev + laya for Claude, Codex, Antigravity
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Browser action decisions: [github.com/nik1tsyganov/jev-mcp/blob/main/docs/browser-decisions.md](https://github.com/nik1tsyganov/jev-mcp/blob/main/docs/browser-decisions.md)

## Limits and data handling

States sent to the `jev` server go to TypeSafe; the `laya` server stays on the machine. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit a7a460d944c8](https://github.com/nik1tsyganov/jev-mcp/tree/a7a460d944c8200c5f0646dcc59226ab9c257b38). Inspected the README, licence status (no licence file) and `src/client.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
