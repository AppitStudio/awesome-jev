# lintobot by Testomat.io (code linter whose rules are plain-language sentences answered by Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Linter where `lintobot.yml` lists intentions such as "no duplicated code" or "no comments that restate the code", and a decision model says how sure it is that each file breaks them, with per-rule error and warning thresholds that drive the exit code. Large files are split into parts, findings name line ranges, and each run reports calls, tokens and cost. It ships agent skills to turn CLAUDE.md or AGENTS.md rules into lintobot rules and to move strict, syntax-level rules to a real linter. On npm as `lintobot` (0.2.0).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/testomatio/lintobot) |
| Maintainer | [Testomat.io (testomatio)](https://github.com/testomatio). Independently curated. |
| Format | npm CLI (`lintobot`, Node 22+ or Bun) |
| Requirements | Node.js 22+ or Bun; a decision-model key: OpenRouter (`openrouter/typesafe/jev-1.14`), TypeSafe directly, or AI/ML API. |
| License | [MIT](https://github.com/testomatio/lintobot/blob/cc189dfd14e07878843f0368298cbfb197ebbcd7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/model/providers.ts`](https://github.com/testomatio/lintobot/blob/cc189dfd14e07878843f0368298cbfb197ebbcd7/src/model/providers.ts) at the pinned commit. |

## When to use

- Teams and coding agents that want fast, cheap checks of style intentions a normal linter can't express.
- Mismatch: strict rules readable from syntax; the README says to keep those in ESLint, RuboCop or Biome.

## How it works

`src/model/providers.ts` sends each rule as a question to TypeSafe's System One API, OpenRouter's Decisions endpoint or AI/ML API's decisions endpoint, all on the TypeSafe wire format; `src/model/client.ts` handles the calls. Integration evidence: [`src/model/providers.ts`](https://github.com/testomatio/lintobot/blob/cc189dfd14e07878843f0368298cbfb197ebbcd7/src/model/providers.ts).

## Get started

Install from npm, pick a model and run it over your files.

```sh
npm install -g lintobot      # or: npx lintobot
export LINTOBOT_MODEL=openrouter/typesafe/jev-1.14
export OPENROUTER_API_KEY=...
lintobot init
lintobot src/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm: [www.npmjs.com/package/lintobot](https://www.npmjs.com/package/lintobot)
- Spec: [github.com/testomatio/lintobot/blob/main/SPEC.md](https://github.com/testomatio/lintobot/blob/main/SPEC.md)

## Limits and data handling

File contents go to the chosen provider and TypeSafe. Answers are probabilities and can move a few points between runs.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit cc189dfd14e0](https://github.com/testomatio/lintobot/tree/cc189dfd14e07878843f0368298cbfb197ebbcd7). Inspected the README, LICENSE and `src/model/providers.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
