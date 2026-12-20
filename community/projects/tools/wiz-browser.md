# wiz-browser

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Browser MCP server with seven tools where your coding agent writes the checklist and Jev picks each click, using DOM first and vision fallback.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sakamoto66/wiz-browser) |
| Maintainer | [sakamoto66](https://github.com/sakamoto66). Independently curated. |
| Format | Node.js MCP server, npm package (MIT) |
| Requirements | Node.js 22+, Chrome, an MCP client, and `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/policies/jev.ts`](https://github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/src/policies/jev.ts) at the pinned commit. |

## When to use

- You want Claude Code, Codex CLI, OpenCode or another MCP client to drive an isolated browser without spending LLM tokens on each click.
- You want code-side checks and loop guards around Jev's element choices.

## How it works

Exposes 7 MCP tools; Jev (`jev-1.16.0` by default) chooses each operation among on-page elements and agent-supplied values (`src/policies/jev*.ts`), with code verifying conditions and refusing unsafe actions. Integration evidence: [`src/policies/jev.ts`](https://github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/src/policies/jev.ts).

## Get started

Install via npx, run `doctor`, set `TYPESAFE_API_KEY`, and register it as an MCP server.

```sh
export TYPESAFE_API_KEY=...
npx -y wiz-browser@latest doctor
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/src/policies/jev.ts](https://github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/src/policies/jev.ts)
- Project README: [github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/README.md](https://github.com/sakamoto66/wiz-browser/blob/74c51c1f0ae824788afea11bd00dcdee527e8b9f/README.md)

## Limits and data handling

Page text, interactive elements and viewport screenshots (including signed-in pages when a profile is used) are sent to TypeSafe. Requires Node 22+ and Chrome. Includes a third-party license file for a bundled Jev-related asset.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 74c51c1f0ae8](https://github.com/sakamoto66/wiz-browser/tree/74c51c1f0ae824788afea11bd00dcdee527e8b9f). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
