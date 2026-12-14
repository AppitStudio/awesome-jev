# jev-plugins by ooo07q (Claude Code plugins where Jev picks the model and effort per prompt and folds away unneeded skills and tools)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Two Claude Code plugins from one marketplace. model-auto-switch has Jev answer 12 fixed questions about each prompt (scope, difficulty, risk) and code picks the model and effort, handing work to a subagent when another model fits. jev-tools-filter asks Jev which skills and tools a prompt needs and shrinks the rest to a line or a name, keeping the prompt cache valid.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ooo07q/jev-plugins) |
| Maintainer | [ooo07q](https://github.com/ooo07q). Independently curated. |
| Format | Claude Code plugins (Python and TypeScript hooks) |
| Requirements | Claude Code with plugin support; a TypeSafe key in `TYPESAFE_API_KEY` or `~/.config/typesafe/api_key`. |
| License | [MIT](https://github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/model-auto-switch/skills/model-auto-switch/scripts/questions.py`](https://github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/plugins/model-auto-switch/skills/model-auto-switch/scripts/questions.py) at the pinned commit. |

## When to use

- Claude Code users with many skills or MCP tools who want smaller per-call context, or automatic model and effort choice per prompt.
- Mismatch: other agent hosts; both plugins rely on Claude Code hooks and subagents.

## How it works

`questions.py` posts the prompt context to TypeSafe's System One API (`jev-latest`) and `route.py` maps the answers to a model and effort; `jev-tools-filter/scripts/judge.py` asks Jev which skill and tool descriptions to keep. If Jev fails on a prompt, nothing changes for that prompt. Integration evidence: [`plugins/model-auto-switch/skills/model-auto-switch/scripts/questions.py`](https://github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/plugins/model-auto-switch/skills/model-auto-switch/scripts/questions.py).

## Get started

Add the marketplace in Claude Code and install the plugins you want; they apply from the next session.

```sh
/plugin marketplace add ooo07q/jev-plugins
/plugin install model-auto-switch@jev-plugins
/plugin install jev-tools-filter@jev-plugins
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- model-auto-switch rules: [github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/plugins/model-auto-switch/skills/model-auto-switch/SKILL.md](https://github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/plugins/model-auto-switch/skills/model-auto-switch/SKILL.md)
- English README: [github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/README.en.md](https://github.com/ooo07q/jev-plugins/blob/a996030e76df83e4fb9651eca13c71d34100467c/README.en.md)

## Limits and data handling

Each prompt, plus skill and tool descriptions, goes to TypeSafe. The token and cost savings in the README are the author's measurements on their own setup. Version 0.3.0, released 2026-12-14.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit a996030e76df](https://github.com/ooo07q/jev-plugins/tree/a996030e76df83e4fb9651eca13c71d34100467c). Inspected the README, LICENSE status and `plugins/model-auto-switch/skills/model-auto-switch/scripts/questions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
