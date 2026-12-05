# Jevkit by Josh Jancula (a Go CLI that lets coding agents classify, rank and ask Jev, with local redaction first)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A local Go CLI with hooks and an MCP server for Codex, Claude Code, OpenCode, Cursor and Antigravity. Agents use it to classify requests, rank the useful lines in noisy tool output and ask structured questions; configured patterns are redacted on your machine before any text goes to Jev, and optional output compaction keeps the original locally. Not the same project as the other Jevkit pages in this catalog.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JoshJancula/jevkit) |
| Maintainer | [Josh Jancula](https://github.com/JoshJancula). Independently curated. |
| Format | Go CLI + agent hooks and MCP server (release binaries) |
| Requirements | macOS, Linux or Windows; a TypeSafe API key (`jevkit key set`). |
| License | [MIT](https://github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/jev/client.go`](https://github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/internal/jev/client.go) at the pinned commit. |

## When to use

- Coding-agent users who want cheap typed classification and ranking of tool output, with redaction before anything leaves the machine.
- Mismatch: a secret scanner; the README says redaction is pattern based and should be checked against your own data.

## How it works

`internal/jev/client.go` calls `https://api.typesafe.ai/v1/systemone` (default endpoint in `internal/jev/config.go`); `internal/redact` strips configured patterns first and `internal/agents` writes the per-agent hooks. Integration evidence: [`internal/jev/client.go`](https://github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/internal/jev/client.go).

## Get started

Install the release binary, store your key and add the hooks for your agent.

```sh
curl -fsSL https://raw.githubusercontent.com/JoshJancula/jevkit/main/install.sh | sh
jevkit key set
jevkit install codex   # or claude, opencode, cursor, antigravity, all
jevkit doctor
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent guide: [github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/docs/AGENT-INTEGRATIONS.md](https://github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/docs/AGENT-INTEGRATIONS.md)
- Redaction notes: [github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/docs/REDACTION.md](https://github.com/JoshJancula/jevkit/blob/f51946982f2f37585c601534d0536abd424859de/docs/REDACTION.md)

## Limits and data handling

Text that survives redaction goes to TypeSafe. Latest release v0.2.1 (2026-10-06); development continues on main.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit f51946982f2f](https://github.com/JoshJancula/jevkit/tree/f51946982f2f37585c601534d0536abd424859de). Inspected the README, LICENSE and `internal/jev/client.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
