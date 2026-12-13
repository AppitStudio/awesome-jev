# jev-browser by gordilovvv (MCP server that drives your real Chrome, with Jev choosing what to click and when a page is ready)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A stdio MCP server with five tools (`open`, `look`, `do`, `task`, `wait`) that controls a real Chrome over the DevTools port: it reads pages, then types and clicks with human-like timing. Jev picks the next element for a task, finds lines that match a query and judges whether a page shows the expected state. There are plugin setups for Claude Code, Codex and DeepSeek Harness. Docs are in Russian; version 0.4.0.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gordilovvv/jev-chrome) |
| Maintainer | [gordilovvv](https://github.com/gordilovvv). Independently curated. |
| Format | MCP server (TypeScript, Node 24, single-file build) |
| Requirements | Node 24+, Chrome started with `--remote-debugging-port=9222`, and `TYPESAFE_API_KEY` in `.env` (or `~/.jev-browser/.env`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/Adapters/Jev/Jev.ts`](https://github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Adapters/Jev/Jev.ts) at the pinned commit. |

## When to use

- Agents that need to work in your logged-in Chrome profile, with a cheap decision model choosing clicks instead of the main LLM reading the whole page.
- Mismatch: headless or sandboxed runs, or a browser profile holding accounts you don't want an agent to touch; it drives the real browser and can act on live sites.

## How it works

`src/Adapters/Jev/Jev.ts` asks Jev step questions (which of up to N unique page elements advances the task), split find questions over page text, and `shows` questions for wait conditions; `JevClient.ts` posts them to `api.typesafe.ai/v1/systemone` (`jev-1.14.0`). The MCP layer in `src/Mcp.ts` exposes the five tools. Integration evidence: [`src/Adapters/Jev/Jev.ts`](https://github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Adapters/Jev/Jev.ts).

## Get started

Run it straight from GitHub with npx against a Chrome debugging port, or install the plugin into Claude Code from a clone.

```sh
google-chrome --remote-debugging-port=9222 &
npx -y github:gordilovvv/jev-chrome http://127.0.0.1:9222
# Claude Code, from a clone:
claude plugin marketplace add . && claude plugin install jev-browser@jev-local
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Plugin setup (Claude Code, Codex, dsh): [github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/plugin/README.md](https://github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/plugin/README.md)
- Jev client: [github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Adapters/Jev/JevClient.ts](https://github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Adapters/Jev/JevClient.ts)
- MCP tools: [github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Mcp.ts](https://github.com/gordilovvv/jev-chrome/blob/6603db6176c411e9256295b7ac98d2b69f557831/src/Mcp.ts)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Page text and element labels from whatever you open, including logged-in pages, go to TypeSafe. Logs are kept locally in `logs/` or `~/.jev-browser`. Created 2026-12-13; docs in Russian.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 6603db6176c4](https://github.com/gordilovvv/jev-chrome/tree/6603db6176c411e9256295b7ac98d2b69f557831). Inspected the README, the repository root (no licence file) and `src/Adapters/Jev/Jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
