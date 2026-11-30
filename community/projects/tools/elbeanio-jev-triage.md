# jev-triage (elbeanio/skills) by Ian George (agent skill that asks Jev one question about every file in a repo at once, so the agent reads the few that rank highest)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Part of a small MIT set of `SKILL.md` agent skills (orient, plan, glossary, afk, overview) tested with Claude Code and Pi. jev-triage is a context firewall: it scores each candidate file or hunk against one precise question in parallel with Jev, ranks rather than filters, and reports what fell below the cut, so the agent reads six files instead of sixty grep hits. The skill warns that every candidate's full contents are uploaded and asks you to check that is acceptable first. Not for logs, multi-hop questions or questions about absence.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/elbeanio/skills) |
| Maintainer | [Ian George](https://github.com/elbeanio). Independently curated. |
| Format | Agent skill (SKILL.md + Node.js script) |
| Requirements | An agent that reads SKILL.md files (Claude Code, Pi); Node.js; a TypeSafe or compatible provider key. |
| License | [MIT](https://github.com/elbeanio/skills/blob/bb87f6844f6b6402677a5e4c8d5fa7e26e01c643/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev-triage/scripts/jev.mjs`](https://github.com/elbeanio/skills/blob/bb87f6844f6b6402677a5e4c8d5fa7e26e01c643/jev-triage/scripts/jev.mjs) at the pinned commit. |

## When to use

- Agent users working in large or unfamiliar repos where reading every grep hit would flood the context.
- Mismatch: private or NDA code you cannot send to a third-party API.

## How it works

`jev-triage/scripts/jev.mjs` sends one request per file or hunk to `https://api.typesafe.ai/v1/systemone` (or another System One endpoint) and ranks by probability. Integration evidence: [`jev-triage/scripts/jev.mjs`](https://github.com/elbeanio/skills/blob/bb87f6844f6b6402677a5e4c8d5fa7e26e01c643/jev-triage/scripts/jev.mjs).

## Get started

Clone and run the installer, which symlinks the skills into the agents found on your machine.

```sh
git clone https://github.com/elbeanio/skills.git
sh skills/install.sh
sh skills/install.sh --check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Skill: [github.com/elbeanio/skills/blob/main/jev-triage/SKILL.md](https://github.com/elbeanio/skills/blob/main/jev-triage/SKILL.md)

## Limits and data handling

Full file contents are uploaded, one request per file; there is no local mode.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit bb87f6844f6b](https://github.com/elbeanio/skills/tree/bb87f6844f6b6402677a5e4c8d5fa7e26e01c643). Inspected the README, LICENSE and `jev-triage/scripts/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
