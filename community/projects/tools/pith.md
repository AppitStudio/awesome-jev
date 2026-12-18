# pith

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

TypeScript + Bun MCP server and CLI for coding-agent code dehydration using Tree-sitter CST chunking and concurrent TypeSafe Jev `noul` ingress scoring.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hjgyuhuk/pith) |
| Maintainer | [hjgyuhuk](https://github.com/hjgyuhuk). Independently curated. |
| Format | MCP server and CLI (TypeScript + Bun, MIT) |
| Requirements | Bun runtime and `TYPESAFE_API_KEY` for live Jev scoring. |
| License | [MIT](https://github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/infrastructure/jev-client.ts`](https://github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/src/infrastructure/jev-client.ts) at the pinned commit. |

## When to use

- Filtering large source files before they enter a coding agent's context window while preserving exact original line numbers.
- Combining deterministic Tree-sitter CST chunking with concurrent Jev `noul` relevance checks.

## How it works

For files above the short-file bypass threshold (`< 12KB` and `< 350` lines), `pith` chunks source with Tree-sitter CST, scores chunks concurrently against the caller's intent via `src/infrastructure/jev-client.ts` calling TypeSafe's `/v1/systemone` endpoint (`noul` primitive), and deterministically assembles a budgeted view of pinned imports, full chunks, skeletons, and omitted line ranges. Integration evidence: [`src/infrastructure/jev-client.ts`](https://github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/src/infrastructure/jev-client.ts).

## Get started

Clone the repository, install dependencies with Bun, and configure `TYPESAFE_API_KEY` before registering the MCP server or invoking the CLI.

```sh
git clone https://github.com/hjgyuhuk/pith.git
cd pith
bun install
export TYPESAFE_API_KEY="your-key"
bun run --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/README.md](https://github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/README.md)
- Jev client implementation: [github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/src/infrastructure/jev-client.ts](https://github.com/hjgyuhuk/pith/blob/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152/src/infrastructure/jev-client.ts)

## Limits and data handling

Source code chunks and intent strings are sent to TypeSafe `/v1/systemone` during live scoring. Token-reduction figures in the README are author examples and were not independently benchmarked.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit a1fdbf82acef](https://github.com/hjgyuhuk/pith/tree/a1fdbf82acef5c04efc80e6fe6fd5b5cc8905152). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
