# jev-ex by WXK-AI (MCP server and dashboard where Jev plans which model handles a coding task, plus a crypto paper-trading demo)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An MCP server, Express API and React dashboard sharing one TypeSafe key. Jev classifies an engineering task (split or not, dominant benchmark category, 0–4 complexity) and returns a model routing plan, and exposes direct choice/score/noul decisions as an MCP tool. A separate paper-trading view has Jev pick BUY/SELL/HOLD from indicators on a simulated balance.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/WXK-AI/jev-ex) |
| Maintainer | [WXK-AI](https://github.com/WXK-AI). Independently curated. |
| Format | Node.js MCP server + Express API + React dashboard |
| Requirements | Node.js 20; `TYPESAFE_API_KEY`; an MCP client (Claude Desktop, Claude Code, Cursor) for the MCP tools. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`mcp-server.js`](https://github.com/WXK-AI/jev-ex/blob/1cad3a59fe615f419c173cb70e59aa6ad170a087/mcp-server.js) at the pinned commit. |

## When to use

- You want an MCP tool that asks Jev how to split and route a coding task across models.
- Mismatch: anything involving real trading; the trading view is a simulation.

## How it works

`mcp-server.js` posts to `api.typesafe.ai/v1/systemone` with three questions per task and maps the answers onto a routing plan; `server/` reuses that logic over HTTP and runs the paper-trading engine. Integration evidence: [`mcp-server.js`](https://github.com/WXK-AI/jev-ex/blob/1cad3a59fe615f419c173cb70e59aa6ad170a087/mcp-server.js).

## Get started

Copy `.env.example`, set your key, and add the MCP server to your client (the README has Claude Code and Desktop snippets).

```sh
git clone https://github.com/WXK-AI/jev-ex && cd jev-ex
npm install
cp .env.example .env   # set TYPESAFE_API_KEY
node mcp-server.js
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- MCP server: [github.com/WXK-AI/jev-ex/blob/1cad3a59fe615f419c173cb70e59aa6ad170a087/mcp-server.js](https://github.com/WXK-AI/jev-ex/blob/1cad3a59fe615f419c173cb70e59aa6ad170a087/mcp-server.js)
- Same maintainer: [jev-opus](jev-opus.md)

## Limits and data handling

No LICENSE file, so no reuse rights are granted. The trading engine is paper-only (simulated USDT, public market data, no exchange account, no real orders) and is not financial advice; without a key it falls back to a local heuristic. The benchmark matrix is static data bundled in the repo, not measured by this catalog. Task text goes to TypeSafe on your key.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 1cad3a59fe61](https://github.com/WXK-AI/jev-ex/tree/1cad3a59fe615f419c173cb70e59aa6ad170a087). Inspected the README, `mcp-server.js` and `server/` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
