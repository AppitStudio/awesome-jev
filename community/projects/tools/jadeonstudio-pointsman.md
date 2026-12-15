# Pointsman by jadeonstudio (typed Jev decisions and bounded evidence workflows for Claude Code and Codex via MCP, CLI and JS; optional local Laya router)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A decision and workflow layer for coding agents. It exposes bounded Choice, Noul and Score judgements through an MCP server, a CLI and a JavaScript API, can route Claude Code subagents to a lighter or stronger model, and gathers evidence across files behind one call. Jev/TypeSafe is the remote provider; a local Laya-based router is the alternative. Not the same project as the other two Pointsman listings.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jadeonstudio/pointsman) |
| Maintainer | [jadeonstudio](https://github.com/jadeonstudio). Independently curated. |
| Format | Node.js CLI, MCP server and JavaScript library |
| Requirements | Node.js; Claude Code or Codex for the host installers. `TYPESAFE_API_KEY` for the Jev provider. The local Laya provider needs Python and a model checkpoint that is currently private on Hugging Face. |
| License | [MIT](https://github.com/jadeonstudio/pointsman/blob/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/constants.mjs`](https://github.com/jadeonstudio/pointsman/blob/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/src/constants.mjs) at the pinned commit. |

## When to use

- You run Claude Code or Codex and want typed Jev judgements (route, check, rank) as MCP tools with logged, bounded workflows.
- Mismatch: a simple drop-in SDK; it is a large, fast-moving project that installs hooks into your agent host.

## How it works

`src/constants.mjs` points the Jev provider at TypeSafe's System One API (`api.typesafe.ai/v1/systemone`); `src/inference.mjs` builds the typed requests and records provider, model and usage for every decision. The Jev provider needs no Python; the local Laya provider is the alternative selected in settings. Integration evidence: [`src/constants.mjs`](https://github.com/jadeonstudio/pointsman/blob/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/src/constants.mjs).

## Get started

Clone to a stable path and review the installer's dry run before letting it write hooks and an MCP entry.

```sh
git clone https://github.com/jadeonstudio/pointsman.git ~/.local/share/pointsman/repository
cd ~/.local/share/pointsman/repository
node bin/pointsman.mjs install --target claude --hooks --dry-run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Integrated plan: [github.com/jadeonstudio/pointsman/blob/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/PLAN.md](https://github.com/jadeonstudio/pointsman/blob/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/PLAN.md)
- Examples folder: [github.com/jadeonstudio/pointsman/tree/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/examples](https://github.com/jadeonstudio/pointsman/tree/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3/examples)

## Limits and data handling

The installer writes hooks, an MCP entry and instruction blocks into Claude Code or Codex; review `--dry-run` first. Decisions send the agent's request context to TypeSafe. The local pointsman-router checkpoint is private while licensing is confirmed, so the local path may not be usable yet. Evaluation claims in the README are the author's.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit d20eb8844ab6](https://github.com/jadeonstudio/pointsman/tree/d20eb8844ab63c73ad91b60a82b41f54f6ac59c3). Inspected the README, LICENSE status and `src/constants.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
