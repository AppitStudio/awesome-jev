# Trevi rules (jev task classifier)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Korean shared rules for Claude Code and Codex, with a `jev.mjs` classifier that asks TypeSafe Jev to pick the kind of a coding-agent task from a one-line summary and an observation card.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jaechi-factory/trevi-rules) |
| Maintainer | [jaechi-factory](https://github.com/jaechi-factory). Independently curated. |
| Format | Rules, skills and a Node.js classifier (MIT) |
| Requirements | Node.js; installed through [trevi-bots](https://github.com/jaechi-factory/trevi-bots); optional `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.mjs`](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.mjs) at the pinned commit. |

## When to use

- You want coding-agent requests classified by kind before choosing a workflow.
- You want a fallback design where low-confidence Jev answers defer to the agent's own judgment.

## How it works

`jev.mjs` sends a generalized one-line summary of the request plus an observation card of fixed-choice values to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0`. Jev picks the task kind; difficulty and flow are then set by rules from the card. Without a key, on failure, or when Jev's confidence is below 0.7, the agent's own classification is used. Integration evidence: [`jev.mjs`](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.mjs).

## Get started

Install from [trevi-bots](https://github.com/jaechi-factory/trevi-bots), which pulls this repository, and set `TYPESAFE_API_KEY` if you want Jev classification. The summary and card values are sent to TypeSafe. Not run on the review host.

## Examples and demos

- Jev classifier: [github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.mjs](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.mjs)
- Classifier tests: [github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.test.mjs](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/jev.test.mjs)
- Project README: [github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/README.md](https://github.com/jaechi-factory/trevi-rules/blob/f14ee926b5664235beaf7fafa43caf66fae81c50/README.md)

## Limits and data handling

README and code comments are in Korean. Jev classification is optional and only decides the task kind. The repository also contains backups of unrelated skills.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit f14ee926b566](https://github.com/jaechi-factory/trevi-rules/tree/f14ee926b5664235beaf7fafa43caf66fae81c50). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
