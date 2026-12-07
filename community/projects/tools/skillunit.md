# SkillUnit by Raúl Jiménez (generates an agent skill from your unit tests, then has a decision model such as Jev check that the skill's descriptions are clear)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An npm package for skills that describe code (a library, API, CLI or SDK). Your existing tests (Vitest, node:test, Jest, Mocha, Jasmine, Bun, Playwright Test or Cypress) record units that SkillUnit turns into a type-checked SKILL.md, so examples stay in sync with the code. A second Test layer covers what code can't prove: a decision model reads the skill and must reach the expected answer to each question, with TypeSafe Jev, OpenAI and Gemini adapters. The README stresses it checks the skill itself, not whether an agent follows it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Elecash/skillunit) |
| Maintainer | [Raúl Jiménez](https://github.com/Elecash) ([@elecash](https://x.com/elecash)). Independently curated. |
| Format | npm package and CLI (TypeScript) |
| Requirements | Node.js, a supported test runner, and for the Test layer a key for the chosen decision model (`TYPESAFE_API_KEY` for Jev; `check --dry-run` needs no key). |
| License | [MIT](https://github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/elecash/status/2130068458264014961)). |
| Jev evidence | [`packages/skillunit/src/models/typesafe.ts`](https://github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/packages/skillunit/src/models/typesafe.ts) at the pinned commit. |

## When to use

- Library and SDK authors who publish agent skills and want them generated from tests and checked for clarity.
- Mismatch: checking whether an agent actually follows a skill; the README says no check can promise that.

## How it works

`packages/skillunit/src/models/typesafe.ts` turns each skill question into a System One request through the official `@typesafe-ai/sdk` (`client.systemOne`, default model `jev-latest` per docs/cli.md); OpenAI and Gemini adapters sit beside it in the same folder. Integration evidence: [`packages/skillunit/src/models/typesafe.ts`](https://github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/packages/skillunit/src/models/typesafe.ts).

## Get started

Install the package and its agent skill, let your coding agent write units, then check the skill.

```sh
npm install --save-dev skillunit
npx skills add https://github.com/Elecash/skillunit --skill skillunit
npx skillunit check --dry-run   # no key needed
npx skillunit check --provider typesafe
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Configuration and providers: [github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/docs/configuration.md](https://github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/docs/configuration.md)
- CLI reference: [github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/docs/cli.md](https://github.com/Elecash/skillunit/blob/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f/docs/cli.md)
- npm: [www.npmjs.com/package/skillunit](https://www.npmjs.com/package/skillunit)

## Limits and data handling

Skill text and questions go to the chosen decision-model provider. The maintainer posted on X on 2026-12-07 that Gemini Decisions was performing better than TypeSafe and OpenAI for SkillUnit, so Jev is one supported provider, not the only one. Published on npm as `skillunit` (0.5.4 when checked).

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit ca00e0d14a87](https://github.com/Elecash/skillunit/tree/ca00e0d14a8761dfdcddfbf24c0d572e820ccc3f). Inspected the README, LICENSE and `packages/skillunit/src/models/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
