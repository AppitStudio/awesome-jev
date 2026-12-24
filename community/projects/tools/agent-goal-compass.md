# Compass (agent-goal-compass)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code plugin that checks whether a new request drifts from the goal you registered at the start, using TypeSafe Jev when a key is configured and Claude otherwise, and warns you when it does.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/azdream/agent-goal-compass) |
| Maintainer | [azdream](https://github.com/azdream). Independently curated. |
| Format | Claude Code plugin (Python scripts; MIT) |
| Requirements | Claude Code 2.1.275 or later and Python 3; optional TypeSafe key (and `curl`) for Jev judgments; tested on macOS. |
| License | [MIT](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/compass/scripts/estc.py`](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/scripts/estc.py) at the pinned commit. |

## When to use

- You want a check that flags feature requests drifting from the original project goal.
- You want drift checks that use Jev when available and fall back to Claude without a key.

## How it works

You register a one-sentence goal per project. `/compass:check` (or optional automatic checks per request) compares the request and recent context with the goal; with a TypeSafe key the judgment goes to `api.typesafe.ai`, otherwise Claude decides. If the request drifts, Compass stops and explains, and you decide whether to continue or change the goal. Integration evidence: [`skills/compass/scripts/estc.py`](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/scripts/estc.py).

## Get started

In Claude Code:

```text
/plugin install compass --marketplace azdream/agent-goal-compass
```

Register a goal in the project, then run `/compass:check`. With a Jev key, each check sends the goal, request and context to TypeSafe and may incur charges. Not installed on the review host.

## Examples and demos

- Compass skill: [github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/SKILL.md](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/SKILL.md)
- Judgment script: [github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/scripts/estc.py](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/skills/compass/scripts/estc.py)
- Project README: [github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/README.md](https://github.com/azdream/agent-goal-compass/blob/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11/README.md)

## Limits and data handling

Experimental; judgments can be wrong. Known secret formats are masked but not guaranteed. README is primarily Japanese, with Korean and English versions.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit d0cf4c5ae3a9](https://github.com/azdream/agent-goal-compass/tree/d0cf4c5ae3a9a63148502b744b47eac8d7b70c11). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
