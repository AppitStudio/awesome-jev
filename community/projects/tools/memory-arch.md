# Memory Arch by Mohamed Ahmed Elsaadi (a Rust long-term memory engine for AI agents that indexes locally and calls Jev only for enrichment and hard recalls)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A memory engine for always-on agents written in Rust. Ingest and recall run locally (keyword and entity indexes, a short-term ring buffer, graph ranking, reminders and a persona layer), and Jev is called in the background for System One judgements such as enrichment and supersession, or on demand at recall; an offline mode makes no Jev calls. It ships a CLI, an HTTP daemon, an MCP server with 17 tools and Python and TypeScript SDKs. The maintainer reports LoCoMo-10 results and small live-Jev costs (about $0.01 for 80 calls).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/KiritoBloom/memory-arch) |
| Maintainer | [Mohamed Ahmed Elsaadi (KiritoBloom)](https://github.com/KiritoBloom). Independently curated. |
| Format | Rust crate + CLI + HTTP daemon + MCP server, with Python and TypeScript SDKs |
| Requirements | Rust (cargo); a TypeSafe API key (`TYPESAFE_API_KEY`) for the Jev paths, or the offline mode with no key. |
| License | [MIT](https://github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.rs`](https://github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/src/jev.rs) at the pinned commit. |

## When to use

- Agent builders who want a self-hosted memory layer where the model call is optional and cheap.
- Mismatch: a drop-in vector database; this is an opinionated agent memory system with its own persona and reminder features.

## How it works

`src/jev.rs` defines the noul, choice and score question types, posts them to `https://api.typesafe.ai/v1/systemone` with default model `jev-1.14.0`, hashes requests for caching and tracks cost; `src/librarian.rs` runs these calls on a background worker so ingest returns in about a millisecond. Integration evidence: [`src/jev.rs`](https://github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/src/jev.rs).

## Get started

Build it with cargo, then ingest and recall from the CLI (add `--offline` for no Jev calls).

```sh
git clone https://github.com/KiritoBloom/memory-arch.git && cd memory-arch
cargo test
export TYPESAFE_API_KEY=...
cargo run --release -- ingest "I live in Denver and I'm allergic to tree nuts." --namespace maya
cargo run --release -- recall "Where does Maya live?" --namespace maya --max-tokens 120
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- MCP config example: [github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/configs/claude_desktop_mcp.json](https://github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/configs/claude_desktop_mcp.json)
- LoCoMo benchmark script: [github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/benchmarks/locomo10_head_to_head.py](https://github.com/KiritoBloom/memory-arch/blob/7e724219e686559ab81c409ca4fdadc99956b9f2/benchmarks/locomo10_head_to_head.py)

## Limits and data handling

Conversation text sent for enrichment or recall goes to TypeSafe with your key. Benchmark and cost figures are the maintainer's own runs. The README quickstart refers to a `memory-arch-rs` folder; in this repository the crate is at the root.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 7e724219e686](https://github.com/KiritoBloom/memory-arch/tree/7e724219e686559ab81c409ca4fdadc99956b9f2). Inspected the README, LICENSE and `src/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
