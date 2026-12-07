# Skill router by King4s (a Rust MCP server that finds third-party agent skills for a project and has Jev score each candidate)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A native Rust stdio MCP server that recommends agent skills from about a hundred public skill sources. A Python indexer builds a SQLite FTS5 index of skill metadata; at request time the server retrieves a BM25 shortlist and sends one comparable typed Score per candidate, in batches of up to 128 questions, to Jev, with OpenAI's Decisions API as fallback (Perplexity is also configurable). It never installs or runs skills, and an exclusion list filters skills before ranking.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/King4s/skill-router) |
| Maintainer | [King4s](https://github.com/King4s). Independently curated. |
| Format | Rust MCP server plus Python indexer |
| Requirements | Rust/Cargo, Python 3 with SQLite FTS5, an authenticated GitHub CLI for indexing, and a TypeSafe API key for the default Jev profile (Unix only for the native server). |
| License | No licence file (Cargo.toml declares MIT) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.rs`](https://github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/src/jev.rs) at the pinned commit. |

## When to use

- Agent users who want skill suggestions for a project ranked by a typed model rather than keyword search alone.
- Mismatch: Windows users of the native server, or anyone who wants skills installed automatically.

## How it works

`decision-providers.json` sets the default profile to Jev (`https://api.typesafe.ai/v1/systemone`, `jev-latest`, `TYPESAFE_API_KEY`); `src/jev.rs` builds the batched `score` questions in the System One wire format and `src/providers.rs` falls back to OpenAI. Integration evidence: [`src/jev.rs`](https://github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/src/jev.rs).

## Get started

Clone, build the skill index with the Python CLI, build the Rust server, then register it as a stdio MCP server in your client.

```sh
git clone https://github.com/King4s/skill-router.git && cd skill-router
python3 -m venv .venv && . .venv/bin/activate
python3 -m pip install -r requirements-offline.txt
python3 -B router.py index --workers 16
cargo build --release --locked
TYPESAFE_API_KEY=... SKILL_ROUTER_DB="$PWD/skills.db" SKILL_ROUTER_PROVIDERS_FILE="$PWD/decision-providers.json" ./target/release/jev-skill-router
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev vs OpenAI evaluation: [github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/docs/evaluations/2026-10-29-jev-openai.json](https://github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/docs/evaluations/2026-10-29-jev-openai.json)
- Provider profiles: [github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/decision-providers.json](https://github.com/King4s/skill-router/blob/7e6c6785548b06675ab334763eb1e225399bef31/decision-providers.json)

## Limits and data handling

Project descriptions and skill metadata go to TypeSafe (or the fallback provider). Recommended skills are third-party code; review them before installing. The README says its dated evaluation receipts are historical. There's no LICENSE file; Cargo.toml declares MIT, but no licence text is granted in the repo.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 7e6c6785548b](https://github.com/King4s/skill-router/tree/7e6c6785548b06675ab334763eb1e225399bef31). Inspected the README, the repository root (no licence file) and `src/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
