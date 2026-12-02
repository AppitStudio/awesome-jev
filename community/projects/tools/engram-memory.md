# Engram by Makoto Suzuki (forget-by-default SQLite memory plugin for coding agents, with Jev as the optional gatekeeper for what to keep)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Single Rust binary that gives coding agents cross-session memory under an Agent Plugins v1.0.0 manifest. Every memory starts with a TTL and expires into a 30-day trash unless it is recalled or marked as a costly lesson; style, ongoing context and failure lessons are stored separately, and nothing silently edits AGENTS.md or SKILL.md (promotions wait for human review). Search is SQLite FTS5 trigram plus a short-query fallback, recall is over MCP, and a local HTML viewer shows the store. During asynchronous sleep consolidation a gatekeeper decides which candidates to keep: zero-dependency local heuristics by default, or Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mlabo-org/engram) |
| Maintainer | [Makoto Suzuki (mlabo-org)](https://github.com/mlabo-org). Independently curated. |
| Format | Rust CLI, MCP server and agent plugin |
| Requirements | Rust toolchain to build; macOS or Linux; optional `typesafe-keychain` command (TypeSafe credentials from the OS keychain) for the Jev gatekeeper. |
| License | [MIT](https://github.com/mlabo-org/engram/blob/f5ce85ac7d48e1d93e9e91779859fe122897b4a2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/judge.rs`](https://github.com/mlabo-org/engram/blob/f5ce85ac7d48e1d93e9e91779859fe122897b4a2/src/judge.rs) at the pinned commit. |

## When to use

- Agent users who want memory that forgets by default and keeps only what earns its place.
- Mismatch: shared team knowledge bases; it is per-user, local SQLite.

## How it works

`src/judge.rs` picks the gatekeeper: with judge mode `jev` it runs the `typesafe-keychain` command found on PATH (or a custom command) with `jev-latest`, and falls back to the local judge when it is missing. Integration evidence: [`src/judge.rs`](https://github.com/mlabo-org/engram/blob/f5ce85ac7d48e1d93e9e91779859fe122897b4a2/src/judge.rs).

## Get started

Build the binary and register it with your agent.

```sh
git clone https://github.com/mlabo-org/engram && cd engram
./scripts/build.sh   # ./bin/engram
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/mlabo-org/engram#readme](https://github.com/mlabo-org/engram#readme)

## Limits and data handling

With the Jev gatekeeper on, memory candidates go to TypeSafe after secret-like tokens are redacted. The background scheduler is macOS launchd; on Linux use systemd timers or cron.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit f5ce85ac7d48](https://github.com/mlabo-org/engram/tree/f5ce85ac7d48e1d93e9e91779859fe122897b4a2). Inspected the README, LICENSE and `src/judge.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
