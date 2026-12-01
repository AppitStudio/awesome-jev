# Proofpress by Continuara Lab (open-source CLI that turns your corrections into reviewed behavioral contracts for coding agents, checked by code or, optionally, by Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Behavioral contracts for Codex, Claude Code and Cursor. When you steer an agent, Proofpress records the choice with its reasons, evidence and the conditions it applies to; you review the guidance and its checks together, and it becomes a contract that hooks supply as context and check at the right moments (covered actions, plans, delivered artifacts), pausing for you on failure. Judgments can be revised or withdrawn with history kept. Path and condition checks run locally without a key; with your own TypeSafe key, Jev handles the checks that need interpretation: reviewing a candidate judgment, spotting conflicts with approved guidance, and evaluating plan and delivery criteria.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/continuara-lab/proofpress-judgment) |
| Maintainer | [Continuara Lab](https://github.com/continuara-lab) (Richard Tang; [@richardt830](https://x.com/richardt830) on X). Independently curated. |
| Format | Python CLI with agent hooks (install script) |
| Requirements | Linux and Git (the installer sets up Python); Codex, Claude Code or Cursor; optional TypeSafe API key for Jev checks. |
| License | [Apache-2.0](https://github.com/continuara-lab/proofpress-judgment/blob/867c234188667e054c8f99fd4f4600cecbf02322/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/richardt830/status/2127827243858899135)). |
| Jev evidence | [`src/judgment_layer/assessment.py`](https://github.com/continuara-lab/proofpress-judgment/blob/867c234188667e054c8f99fd4f4600cecbf02322/src/judgment_layer/assessment.py) at the pinned commit. |

## When to use

- Developers tired of agents repeating the same mistakes across sessions.
- Mismatch: teams wanting a hosted policy service; it is a local CLI.

## How it works

`src/judgment_layer/assessment.py` posts the judgment, context and evidence to `https://api.typesafe.ai/v1/systemone` for the optional semantic checks; deterministic checks never call Jev. Integration evidence: [`src/judgment_layer/assessment.py`](https://github.com/continuara-lab/proofpress-judgment/blob/867c234188667e054c8f99fd4f4600cecbf02322/src/judgment_layer/assessment.py).

## Get started

Run the installer for your agent, then capture your first judgment.

```sh
curl -fsSL https://raw.githubusercontent.com/continuara-lab/proofpress-judgment/main/install.sh | bash -s -- --agents claude-code
proofpress enforce install --host claude-code            # preview
proofpress enforce install --host claude-code --confirm
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Local walkthrough: [github.com/continuara-lab/proofpress-judgment/blob/main/docs/LOCAL-ALPHA.md](https://github.com/continuara-lab/proofpress-judgment/blob/main/docs/LOCAL-ALPHA.md)

## Limits and data handling

With Jev checks on, task text, plans and declared artifact contents go to TypeSafe. Hooks run on every covered tool event.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 867c23418866](https://github.com/continuara-lab/proofpress-judgment/tree/867c234188667e054c8f99fd4f4600cecbf02322). Inspected the README, LICENSE and `src/judgment_layer/assessment.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
