# systemone-mcp

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Prebuilt Rust MCP server exposing `systemone_evaluate` (`choice`/`score`/`noul`) and `systemone_list_models` for TypeSafe Jev and compatible local System One backends.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/es11225599/systemone-mcp) |
| Maintainer | [es11225599](https://github.com/es11225599). Independently curated. |
| Format | Rust MCP server with npm (`@es11225599/systemone-mcp`) and crates.io packages (MIT) |
| Requirements | Node.js (`npx`/`bunx`) or Rust (`cargo`), plus `SYSTEMONE_BASE_URL` / `SYSTEMONE_API_KEY` / `SYSTEMONE_MODEL` pointing at TypeSafe Jev or a local System One backend. |
| License | [MIT](https://github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.rs`](https://github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/src/client.rs) at the pinned commit. |

## When to use

- You want an MCP server that works out of the box via `npx` or `cargo` to expose typed System One questions to Claude Code or other MCP clients.
- You want one MCP tool surface that can target TypeSafe Jev (`https://api.typesafe.ai`) or local Ollama/Kev/Laya System One endpoints.

## How it works

Acts as a thin, schema-validated stdio MCP passthrough (`src/client.rs`) that forwards `systemone_evaluate` calls to `POST {SYSTEMONE_BASE_URL}/v1/systemone` and `systemone_list_models` to `GET {SYSTEMONE_BASE_URL}/v1/models` with optional Bearer authentication. Integration evidence: [`src/client.rs`](https://github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/src/client.rs).

## Get started

Run via `npx` or `cargo` and set `SYSTEMONE_BASE_URL`, `SYSTEMONE_API_KEY`, and `SYSTEMONE_MODEL` (defaults to local Ollama `nimble`; set to TypeSafe for Jev).

```sh
SYSTEMONE_BASE_URL=https://api.typesafe.ai SYSTEMONE_MODEL=jev-latest npx -y @es11225599/systemone-mcp
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Rust System One HTTP client: [github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/src/client.rs](https://github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/src/client.rs)
- Cross-platform npm binary launcher: [github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/bin/systemone-mcp.js](https://github.com/es11225599/systemone-mcp/blob/61959fe86259c039b3fb9252d6370f6f89f0854b/bin/systemone-mcp.js)

## Limits and data handling

Default configuration targets local Ollama (`http://localhost:11434`, `nimble`); TypeSafe Jev requires explicitly setting `SYSTEMONE_BASE_URL`, `SYSTEMONE_API_KEY`, and a Jev model ID.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 61959fe86259](https://github.com/es11225599/systemone-mcp/tree/61959fe86259c039b3fb9252d6370f6f89f0854b). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
