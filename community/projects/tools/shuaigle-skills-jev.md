# Shuaigle skills by Youm (16 Claude Code and Codex skills with an opt-in Jev router for skills and subagent model and effort)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Chinese-language set of 16 agent skills for Claude Code and Codex (grill, to-spec, to-tickets, implement, review, tdd and more), adapted from mattpocock/skills. Its `jev` skill, off until you turn it on, asks Jev which optional skills to load for a piece of work and which model and reasoning effort a planned subagent should get, from the combinations the host actually supports; Codex hooks and a Claude Code mod apply the answer.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Shuaigle/skills) |
| Maintainer | [Youm (Shuaigle)](https://github.com/Shuaigle). Independently curated. |
| Format | Agent skills + Codex hooks + Claude Code plugin |
| Requirements | Claude Code or Codex; Python 3 and `JEV_API_KEY` for the jev skill. |
| License | [MIT](https://github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/jev/scripts/route.py`](https://github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/scripts/route.py) at the pinned commit. |

## When to use

- Claude Code or Codex users who want subagents started on a cheaper model or effort when the task allows, decided per work unit.
- Mismatch: English-only readers; the README and skills are in Chinese.

## How it works

`skills/jev/scripts/route.py` sends a sanitised work summary and the candidate skills or model/effort pairs to `api.typesafe.ai/v1/systemone` as Choice questions; `codex_gate.py` and `claude/register.js` apply the result. Integration evidence: [`skills/jev/scripts/route.py`](https://github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/scripts/route.py).

## Get started

Install the skills, then enable Jev routing by hand in a session.

```sh
npx skills@latest add Shuaigle/skills
# in a session, after setting JEV_API_KEY:
/jev on subagent
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Codex routing: [github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/references/codex-native.md](https://github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/references/codex-native.md)
- Claude routing: [github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/references/claude-native.md](https://github.com/Shuaigle/skills/blob/fb38cdea159dc13aa37ac0286372a97247b08187/skills/jev/references/claude-native.md)

## Limits and data handling

A short work summary and the candidate list go to TypeSafe; the skill says no credentials, private paths or repository content are sent. Some skills are adapted from mattpocock/skills and shadcn/improve under their own licences (see `LICENSES/`).

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit fb38cdea159d](https://github.com/Shuaigle/skills/tree/fb38cdea159dc13aa37ac0286372a97247b08187). Inspected the README, LICENSE and `skills/jev/scripts/route.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
