# decision-gate by Rahul Meghwal (a Claude Code skill and optional hook that asks Jev for a second opinion before the agent deletes, pushes or spends)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Claude Code skill plus an optional PreToolUse hook. Before a risky step the agent sends the situation to a separate decision model: three yes/no questions (is it irreversible? is information missing? did the user ask for it?) and a choice over the options, which the script turns into PROCEED, CONFIRM or ESCALATE. It acts alone only above a 0.6 confidence floor (0.85 for high-stakes or irreversible actions). Jev is the default for text; Gemini Decision 1 handles images, PDFs, audio or video and is the text fallback, and `--stakes high` asks both and keeps the stricter verdict. The hook interrupts only when the verdict isn't PROCEED and the action looks irreversible, and fails open on errors. With no key it returns UNAVAILABLE and the skill falls back to a manual checklist.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rakoo04/decision-gate) |
| Maintainer | [Rahul Meghwal (rakoo04)](https://github.com/rakoo04). Independently curated. |
| Format | Agent skill (SKILL.md) + Python stdlib scripts |
| Requirements | Claude Code (or any agent that reads skills), Python 3; a `TYPESAFE_API_KEY` (and optionally a `GEMINI_API_KEY` for media) in `~/.config/decision-gate/.env`. |
| License | [MIT](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/meghwal11/status/2131388536654119379)). |
| Jev evidence | [`scripts/gate.py`](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/scripts/gate.py) at the pinned commit. |

## When to use

- Adding a cheap, calibrated pause before a coding agent runs `rm -rf`, force-pushes, publishes or spends.
- Mismatch: a hard security boundary; the hook fails open on errors and only interrupts actions that look irreversible.

## How it works

`scripts/gate.py` posts `{state, model: "jev-latest", questions}` to `https://api.typesafe.ai/v1/systemone` with noul and choice questions, then merges the probabilities and confidence into a verdict; `scripts/hook.py` runs it on Bash and file-edit tool calls. Integration evidence: [`scripts/gate.py`](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/scripts/gate.py).

## Get started

Install the skill, add your key, and optionally register the hook.

```sh
npx skills add rakoo04/decision-gate -g -a claude-code
mkdir -p ~/.config/decision-gate && echo 'TYPESAFE_API_KEY=<key>' > ~/.config/decision-gate/.env && chmod 600 ~/.config/decision-gate/.env
# optional: add scripts/hook.py as a PreToolUse hook in ~/.claude/settings.json (see README)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (install, hook, how verdicts work): [github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/README.md](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/README.md)
- Skill instructions: [github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/SKILL.md](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/SKILL.md)
- Hook script: [github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/scripts/hook.py](https://github.com/rakoo04/decision-gate/blob/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1/scripts/hook.py)

## Limits and data handling

The pending action and its context leave your machine for TypeSafe (or Google for media); don't include secrets. On Gemini's free tier Google may use inputs. Thresholds are the author's defaults. Unofficial; no affiliation with TypeSafe or Anthropic.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit de4c8b1c2a17](https://github.com/rakoo04/decision-gate/tree/de4c8b1c2a1744bdaf7ceeecd36e77ce52c443f1). Inspected the README, LICENSE and `scripts/gate.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
