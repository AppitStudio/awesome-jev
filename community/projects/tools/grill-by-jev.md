# grill-by-jev

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Codex and Claude Code skill that uses TypeSafe Jev by default to skip already answered or low-risk requirements questions and to point out conflicting decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/imal1/grill-by-jev) |
| Maintainer | [imal1](https://github.com/imal1). Independently curated. |
| Format | Agent skill (TypeScript, Node.js) |
| Requirements | Node.js 22.18+; Codex or Claude Code; TYPESAFE_API_KEY, or another configured provider such as a local Magpie gateway. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [skills/grill-by-jev/scripts/decision.ts](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/scripts/decision.ts), [skills/grill-by-jev/SKILL.md](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/SKILL.md) at the pinned commit. |

## When to use

- You want a coding agent to gather requirements without repeating questions you already answered.
- You want to review a saved list of decisions before implementation.

## How it works

The coding agent conducts a requirements interview. Jev scores candidate questions against what the user has already said, and the skill leaves the user to confirm or revise the final decision list. If the decision service is unavailable, the agent asks every question in turn. Integration evidence: [skills/grill-by-jev/scripts/decision.ts](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/scripts/decision.ts), [skills/grill-by-jev/SKILL.md](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/SKILL.md) at the pinned commit.

## Get started

Install into a project:

```sh
npx skills add imal1/grill-by-jev --skill grill-by-jev
```

Set TYPESAFE_API_KEY and start a new session. Invoke /grill-by-jev in Claude Code or $grill-by-jev in Codex with a topic. Live scoring sends the interview context to the selected provider and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/README.md)
- Jev integration: [skills/grill-by-jev/scripts/decision.ts](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/scripts/decision.ts)
- Jev integration: [skills/grill-by-jev/SKILL.md](https://github.com/imal1/grill-by-jev/blob/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf/skills/grill-by-jev/SKILL.md)

## Limits and data handling

No license file was present at the reviewed commit, and the README and interface notes are written in Chinese. Your original wording, candidate questions and decisions are sent to the chosen provider. Sessions are saved locally in the user's state directory. Gemini or OpenAI decision models can be selected instead of Jev.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit c2ce259f03a2](https://github.com/imal1/grill-by-jev/tree/c2ce259f03a20b0aa2ad79c27e73e6a1619e28cf). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
