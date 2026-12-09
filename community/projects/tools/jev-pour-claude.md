# Jev pour Claude by Sudosite (a French Claude Code and Cowork plugin: a skill plus four local MCP tools for bulk typed decisions over CSV, JSON and text lists)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A French-language Claude plugin that hands repetitive decisions to Jev: sorting, classifying and scoring long lists such as bank transactions, emails, job offers, article summaries or duplicates. The `jev` skill tells Claude when to use Jev and how to write questions, set a threshold and review doubtful cases; a dependency-free Node server adds `jev_status`, `jev_evaluate`, `jev_run_file` (CSV, JSON or JSONL files, or up to 2,000 inline rows, with de-duplication, resumable runs, a cost cap and masking of IBANs, long numbers and emails before sending) and `jev_calibrate` (accuracy per threshold from known answers, no Jev call).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Sudosite/jev) |
| Maintainer | [Sudosite](https://github.com/Sudosite). Independently curated. |
| Format | Claude Code / Claude desktop plugin (skill + Node MCP server) |
| Requirements | Node 18+, Claude Code or a Cowork session in the Claude desktop app, and an OpenRouter key (model `typesafe/jev-1.14`) or a TypeSafe key (`jev-latest`), read from `OPENROUTER_API_KEY`/`TYPESAFE_API_KEY` or `~/.config/jev/key`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/jev-mcp.mjs`](https://github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/server/jev-mcp.mjs) at the pinned commit. |

## When to use

- French-speaking Claude users who repeat the same decision over hundreds of rows (categorise a bank statement, triage mail exports).
- Mismatch: plain Claude chats without local tools, or one-off judgments where Claude alone is enough.

## How it works

`server/jev-mcp.mjs` picks OpenRouter (`typesafe/jev-1.14`) or TypeSafe (`jev-latest`) from the key and posts state and typed questions to `<base>/v1/systemone`; `skills/jev/SKILL.md` and its references (patterns, thresholds, use cases) guide Claude. Integration evidence: [`server/jev-mcp.mjs`](https://github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/server/jev-mcp.mjs).

## Get started

Add the marketplace and install the plugin in Claude Code, store a key in `~/.config/jev/key`, then ask Claude to check that Jev is ready.

```sh
/plugin marketplace add Sudosite/jev
/plugin install jev@sudo-site
/reload-plugins
mkdir -p ~/.config/jev && printf '%s' 'YOUR_KEY' > ~/.config/jev/key && chmod 600 ~/.config/jev/key
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Skill: [github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/SKILL.md](https://github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/SKILL.md)
- Threshold guide: [github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/references/confiance-et-seuils.md](https://github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/references/confiance-et-seuils.md)
- Use cases: [github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/references/cas-d-usage.md](https://github.com/Sudosite/jev/blob/bbcd377db21a576cc444597d2588ecb1debdb9ef/skills/jev/references/cas-d-usage.md)

## Limits and data handling

Row text is sent to OpenRouter or TypeSafe after the built-in masking; masking is pattern-based and won't catch every personal detail. Documentation is in French. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit bbcd377db21a](https://github.com/Sudosite/jev/tree/bbcd377db21a576cc444597d2588ecb1debdb9ef). Inspected the README, the repository root (no licence file), `server/jev-mcp.mjs` and `skills/jev/SKILL.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
