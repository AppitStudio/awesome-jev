# webscout by Pau (verified web search where Jev judges every hit, page and extracted record)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A Rust research agent that searches the web and returns verified results, as a CLI, an HTTP API with a web UI, and an MCP server for Claude Code, opencode and other assistants. A generative model plans queries and extracts records; Jev does the judging and writes nothing: which hits are worth fetching, whether a page tries to address the model, whether each extracted value is actually present in its source, and whether the evidence answers the question. Handles both cited answers and count-driven "harvest" lists.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/p4u/webscout) |
| Maintainer | [Pau (p4u)](https://github.com/p4u). Independently curated. |
| Format | Rust CLI + HTTP API/web UI + MCP server (Docker image) |
| Requirements | Rust or Docker; a `TYPESAFE_API_KEY` and a key for the writer model (OpenRouter by default); the Obscura headless browser (bundled in the image). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/typesafe.rs`](https://github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/typesafe.rs) at the pinned commit. |

## When to use

- Agent web research where extracted facts must be checked against the page they came from, not trusted from the writer model.
- Mismatch: bulk collection of personal contact data (privacy law such as GDPR may restrict it), or setups that cannot send page text to TypeSafe and a second model provider.

## How it works

`src/typesafe.rs` is the client for `https://api.typesafe.ai/v1/systemone`, batching grounding checks per page; `src/scout.rs` runs the plan → search → Jev triage → fetch → extract → Jev verify loop and stops on target count, barren rounds or a round ceiling. Integration evidence: [`src/typesafe.rs`](https://github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/typesafe.rs).

## Get started

Run the published container with your TypeSafe and writer-model keys, or build the CLI with Cargo.

```sh
docker run --rm -p 8080:8080 -e TYPESAFE_API_KEY=... -e WEBSCOUT_LLM_API_KEY=... \
  -e WEBSCOUT_PASSWORD=choose-a-password ghcr.io/p4u/webscout:latest
# UI: http://localhost:8080   MCP: http://localhost:8080/mcp
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (architecture, loop, mission shapes, configuration): [github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/README.md](https://github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/README.md)
- Search loop: [github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/scout.rs](https://github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/scout.rs)
- MCP server: [github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/mcp.rs](https://github.com/p4u/webscout/blob/f78192e3c30ed2bde200a7647c9e1193890d73a9/src/mcp.rs)

## Limits and data handling

No licence file on the reviewed commit (`Cargo.toml` declares Apache-2.0, but no licence text is published), so do not treat it as open source until a LICENSE is added. Page text goes to TypeSafe and the writer-model provider. Runs have no time limit and can spend many calls; set a password on any public host, as the README requires. Harvest examples collect organisations' contact emails; check the rules that apply before collecting personal data.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit f78192e3c30e](https://github.com/p4u/webscout/tree/f78192e3c30ed2bde200a7647c9e1193890d73a9). Inspected the README, the repository root (no licence file) and `src/typesafe.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
