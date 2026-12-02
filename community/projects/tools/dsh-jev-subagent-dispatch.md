# dsh-jev-subagent-dispatch by Vitaliy Ryumshyn (DeepSeek Harness plugin where Jev recommends which cheap subagent model should take a turn)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Plugin for DeepSeek Harness that asks Jev a handful of atomic questions about each task (task class, effort, blast radius), applies your routing policy and appends a dispatch recommendation: which subagent model route should take the turn. Routine classes such as mechanical edits, bug fixes, research and review can go to cheaper models; refactors, feature work and chat stay with the main model, and a stricter `careful` profile delegates only mechanical work. The recommendation is advice, not enforcement: the harness's own Subagent plugin performs the handoff and the main agent can ignore it. A settings card offers only the models your subagent allowlist permits. Verified by the maintainer with DeepSeek Harness 0.2.2-rc.5.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vitas/dsh-jev-subagent-dispatch) |
| Maintainer | [Vitaliy Ryumshyn (vitas)](https://github.com/vitas). Independently curated. |
| Format | DeepSeek Harness plugin (ESM, `dsh plugin add`) |
| Requirements | DeepSeek Harness with its Subagent plugin active; a TypeSafe, OpenRouter or B.AI key for Jev. |
| License | [MIT](https://github.com/vitas/dsh-jev-subagent-dispatch/blob/f7735a053b721a5bf632d32efec69c03dd333c64/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/client.js`](https://github.com/vitas/dsh-jev-subagent-dispatch/blob/f7735a053b721a5bf632d32efec69c03dd333c64/lib/client.js) at the pinned commit. |

## When to use

- DeepSeek Harness users who want routine turns handed to cheaper subagent models.
- Mismatch: enforced routing; it only recommends. Distinct from the listed dsh-agent-dispatch, which advises without routing models.

## How it works

`lib/client.js` has presets for TypeSafe (`https://api.typesafe.ai/v1/systemone`), OpenRouter's System One API and B.AI's Decisions API, all with `jev-1.13.0`; the same rubric and policy apply whichever provider answers. Integration evidence: [`lib/client.js`](https://github.com/vitas/dsh-jev-subagent-dispatch/blob/f7735a053b721a5bf632d32efec69c03dd333c64/lib/client.js).

## Get started

Add the plugin from a local checkout, then pick a model per role in its settings card.

```sh
git clone https://github.com/vitas/dsh-jev-subagent-dispatch
dsh plugin --profile web add /path/to/dsh-jev-subagent-dispatch
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Measuring impact: [github.com/vitas/dsh-jev-subagent-dispatch#measuring-impact](https://github.com/vitas/dsh-jev-subagent-dispatch#measuring-impact)

## Limits and data handling

Task text and context go to the chosen Jev provider on every routed turn. The README asks you to measure the recommendation's quality before trusting it.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit f7735a053b72](https://github.com/vitas/dsh-jev-subagent-dispatch/tree/f7735a053b721a5bf632d32efec69c03dd333c64). Inspected the README, LICENSE and `lib/client.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
