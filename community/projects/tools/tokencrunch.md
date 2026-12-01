# tokencrunch by Eyal Toledano (Rust context optimizer for coding agents that distills tool output offline or with Jev before it fills the context window)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Single Rust binary that sits in the hooks of Antigravity (`agy`), Claude Code, Codex, Pi/Oh-My-Pi, Orca and Grok Bot, or in front of any client as a proxy. It spills noisy build, test and git logs to disk and keeps a distilled version, narrows file reads to the relevant lines, blocks repeated identical reads and failing commands, prunes old context and writes verbatim anchors before compaction. Scoring runs fully offline with a 21 MB Ettin-17M reranker, or in hybrid or Jev-only mode, where Jev judges which lines matter; the README reports 96% agreement between the offline scorer and Jev. Its benchmark figures are the author's own.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/eyaltoledano/tokencrunch) |
| Maintainer | [Eyal Toledano](https://github.com/eyaltoledano). Independently curated. |
| Format | Rust CLI, hooks and MCP server (Homebrew, crates.io, npm, prebuilt binaries) |
| Requirements | One of the supported agent harnesses; a TypeSafe API key only for hybrid or Jev mode. |
| License | [MIT](https://github.com/eyaltoledano/tokencrunch/blob/0c6303c74b7721fed02944fadbd49f6bfc705096/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.rs`](https://github.com/eyaltoledano/tokencrunch/blob/0c6303c74b7721fed02944fadbd49f6bfc705096/src/jev.rs) at the pinned commit. |

## When to use

- Heavy coding-agent users whose sessions fill up with build and test logs.
- Mismatch: anyone who does not want hooks rewriting tool output; it changes what the agent sees.

## How it works

`src/jev.rs` posts candidate lines and the query as typed questions to `https://api.typesafe.ai/v1/systemone`; `tokencrunch mode hybrid|jev` switches it on, and `local` keeps everything offline. Integration evidence: [`src/jev.rs`](https://github.com/eyaltoledano/tokencrunch/blob/0c6303c74b7721fed02944fadbd49f6bfc705096/src/jev.rs).

## Get started

Install, pick a mode, wire it into your harness and check it.

```sh
brew install eyaltoledano/tap/tokencrunch   # or: cargo install tokencrunch
tokencrunch mode local      # or: tokencrunch setup && tokencrunch mode hybrid
tokencrunch install
tokencrunch doctor
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/eyaltoledano/tokencrunch/releases](https://github.com/eyaltoledano/tokencrunch/releases)

## Limits and data handling

In hybrid or Jev mode, snippets of tool output and code go to TypeSafe. `install` edits harness config files (with .bak backups).

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 0c6303c74b77](https://github.com/eyaltoledano/tokencrunch/tree/0c6303c74b7721fed02944fadbd49f6bfc705096). Inspected the README, LICENSE and `src/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
