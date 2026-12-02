# jev-mcp by Monroe Stone (hardened Ruby MCP server: Jev fact-checks, a fixed "worth building?" rubric and disk-backed code review)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Zero-dependency Ruby stdio MCP server that gives coding agents four Jev tools: `fact_check` (one claim against evidence or a local file), `decide`, `worth_building` (a fixed four-question rubric whose verdict, such as SKIP, ONE_LINER_ONLY or BUILD, is computed in Ruby) and `review_code` (reads the file from disk and scores each method KEEP, INLINE, DELETE and so on). Rubrics and policy maths live in code and files are read from disk, so the calling model can't reframe the question. Secrets and PII are scrubbed before any request, disk reads are confined to allowed roots and answers are cached.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/StoneHub/jev-mcp) |
| Maintainer | [Monroe Stone (StoneHub)](https://github.com/StoneHub). Independently curated. |
| Format | Ruby MCP server (stdio) |
| Requirements | Ruby 3.0+ (no gems); a TypeSafe API key (`TYPESAFE_API_KEY` or `~/.config/jev.env`); an MCP client such as Claude Code. |
| License | [MIT](https://github.com/StoneHub/jev-mcp/blob/a938fbaca06540e886f8dbd73c6fa73d228e38e4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev_client.rb`](https://github.com/StoneHub/jev-mcp/blob/a938fbaca06540e886f8dbd73c6fa73d228e38e4/lib/jev_client.rb) at the pinned commit. |

## When to use

- Agent users who want a second opinion the agent can't steer, and a brake on over-building.
- Mismatch: general-purpose Jev access; the tools are deliberately narrow.

## How it works

`lib/jev_client.rb` posts to `https://api.typesafe.ai/v1/systemone` with `jev-latest`; `server.rb` builds the fixed rubric questions and applies the verdict thresholds in Ruby. Integration evidence: [`lib/jev_client.rb`](https://github.com/StoneHub/jev-mcp/blob/a938fbaca06540e886f8dbd73c6fa73d228e38e4/lib/jev_client.rb).

## Get started

Clone it and add the server to your MCP client config.

```sh
git clone https://github.com/StoneHub/jev-mcp ~/jev-mcp
export TYPESAFE_API_KEY=...
# ~/.claude.json: "mcpServers": {"jev": {"command": "ruby", "args": ["/path/to/jev-mcp/server.rb"]}}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tools and hardening notes: [github.com/StoneHub/jev-mcp#readme](https://github.com/StoneHub/jev-mcp#readme)

## Limits and data handling

Scrubbed claims, evidence excerpts and code from allowed roots go to TypeSafe. Paths such as `.env*`, keys and `.ssh` are blocked.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit a938fbaca065](https://github.com/StoneHub/jev-mcp/tree/a938fbaca06540e886f8dbd73c6fa73d228e38e4). Inspected the README, LICENSE and `lib/jev_client.rb` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
