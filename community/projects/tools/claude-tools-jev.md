# claude-tools by ooo07q (Claude Code plugins where Jev picks the model and effort per prompt and folds away unneeded skills)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Two Claude Code plugins and an Obsidian template. `model-auto-switch` asks Jev 11 fixed questions about each prompt (scope, difficulty, risk, how much thought) and code picks the model, via a subagent, or the effort level. `jev-tools-filter` asks Jev which skills and tools a prompt needs and keeps only the names of the rest in context; on the author's 60-skill setup context dropped from about 35,000 to 16,000 tokens per call. `llm-wiki` is a Karpathy-style notes-to-wiki template.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ooo07q/claude-tools) |
| Maintainer | [TC (ooo07q)](https://github.com/ooo07q). Independently curated. |
| Format | Claude Code plugin marketplace (Python hooks) |
| Requirements | Claude Code; a TypeSafe API key (`TYPESAFE_API_KEY` or `~/.config/typesafe/api_key`); Obsidian for the wiki template. |
| License | [MIT](https://github.com/ooo07q/claude-tools/blob/58b1aa7c295a5fa76f091e840f4a2c5c066c8d98/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/jev-tools-filter/scripts/judge.py`](https://github.com/ooo07q/claude-tools/blob/58b1aa7c295a5fa76f091e840f4a2c5c066c8d98/plugins/jev-tools-filter/scripts/judge.py) at the pinned commit. |

## When to use

- Claude Code users with many skills or who want cheaper model selection per prompt.
- Mismatch: if you always want one fixed model; the router will switch it.

## How it works

`plugins/jev-tools-filter/scripts/judge.py` and `plugins/model-auto-switch/skills/model-auto-switch/scripts/route.py` call `https://api.typesafe.ai/v1/systemone` from prompt hooks and apply the answers in code. Integration evidence: [`plugins/jev-tools-filter/scripts/judge.py`](https://github.com/ooo07q/claude-tools/blob/58b1aa7c295a5fa76f091e840f4a2c5c066c8d98/plugins/jev-tools-filter/scripts/judge.py).

## Get started

Add the marketplace in Claude Code and install the plugins you want.

```sh
/plugin marketplace add ooo07q/claude-tools
/plugin install model-auto-switch@claude-tools
/plugin install jev-tools-filter@claude-tools
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English README with measurements: [github.com/ooo07q/claude-tools/blob/main/README.en.md](https://github.com/ooo07q/claude-tools/blob/main/README.en.md)

## Limits and data handling

Each prompt (and the list of skill descriptions for the filter) goes to TypeSafe before Claude sees it. Savings figures are the author's own measurements.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 58b1aa7c295a](https://github.com/ooo07q/claude-tools/tree/58b1aa7c295a5fa76f091e840f4a2c5c066c8d98). Inspected the README, LICENSE and `plugins/jev-tools-filter/scripts/judge.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
