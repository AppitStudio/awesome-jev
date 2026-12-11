# jev-classify-mcp by Benjamin Modayil (an MCP server that lets a coding agent ask Jev typed questions, one state or up to 500 at a time, with the key kept out of the MCP config)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An unofficial MCP server with three tools: `classify` asks typed questions (choice, score, bool/noul, box) about one state, `classify_batch` asks the same questions about 1 to 500 states (four requests in flight, failed items don't stop the rest), and `list_models` checks the endpoint and key at no cost. Results mirror Pi's `models.classify()` fields, so a script written for Pi works after changing the call line. The key is read from the environment, supplied by a launcher or secret manager rather than the MCP config. `TYPESAFE_BASE_URL` can point at a System One-compatible gateway or credential proxy (Vercel AI Gateway was checked live by the author). Malformed probabilities are rejected, and each result reports usage and cost.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/benjaminmodayil/jev-classify-mcp) |
| Maintainer | [Benjamin Modayil](https://github.com/benjaminmodayil). Independently curated. |
| Format | TypeScript MCP server (Node 22.18+, run from source), v0.1.0 |
| Requirements | Node.js 22.18+ and pnpm; a TypeSafe API key (or a System One-compatible proxy that holds one). Live calls are billed by TypeSafe or the proxy. |
| License | [MIT](https://github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/src/jev.ts) at the pinned commit. |

## When to use

- Giving a coding agent cheap, typed yes/no, choice and score answers over many items (triaging logs, tickets, diffs) without writing a script.
- Mismatch: free-text answers, or a setup where the agent itself must not be able to spend on TypeSafe.

## How it works

`src/jev.ts` posts `{model, state, questions}` to `{TYPESAFE_BASE_URL}/v1/systemone` (default `https://api.typesafe.ai`, model `jev-latest`), validates each answer, and rounds probabilities; `src/mcp.ts` exposes the three tools. Integration evidence: [`src/jev.ts`](https://github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/src/jev.ts).

## Get started

Clone and install, write a small launcher that exports the key from your secret manager, then register the launcher with your MCP client.

```sh
git clone https://github.com/benjaminmodayil/jev-classify-mcp.git && cd jev-classify-mcp
pnpm install
# launcher: export TYPESAFE_API_KEY from your secret store, then exec node src/server.ts
claude mcp add --scope user jev -- /path/to/launcher
pnpm run verify:live -- /path/to/launcher
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (tools, question types, proxy setup): [github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/README.md](https://github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/README.md)
- MCP tool definitions: [github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/src/mcp.ts](https://github.com/benjaminmodayil/jev-classify-mcp/blob/2596470c12413c2feedb0e7f19fdb78042561b92/src/mcp.ts)
- Tests: [github.com/benjaminmodayil/jev-classify-mcp/tree/2596470c12413c2feedb0e7f19fdb78042561b92/test](https://github.com/benjaminmodayil/jev-classify-mcp/tree/2596470c12413c2feedb0e7f19fdb78042561b92/test)

## Limits and data handling

Every state the agent sends goes to TypeSafe or the configured proxy. Cost figures are the endpoint's own when reported, otherwise a projection from list price. Not published to npm; first commit 2026-12-11. Unofficial; no affiliation with TypeSafe or Pi.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 2596470c1241](https://github.com/benjaminmodayil/jev-classify-mcp/tree/2596470c12413c2feedb0e7f19fdb78042561b92). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
