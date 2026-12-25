# Decisions plugin for Antigravity

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Antigravity plugin with a skill and a dependency-free Node runner that asks OpenRouter decision models, Jev by default, typed choice, noul, score or box questions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theJingqiZhou/decisions-plugin-agy) |
| Maintainer | [theJingqiZhou](https://github.com/theJingqiZhou). Independently curated. |
| Format | Antigravity plugin: skill plus Node.js runner (Apache-2.0) |
| Requirements | Node.js 20+ and an OpenRouter API key (`OPENROUTER_API_KEY`). |
| License | [Apache-2.0](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/decisions/scripts/decide.mjs`](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/scripts/decide.mjs) at the pinned commit. |

## When to use

- You use Google Antigravity and want agents to ask typed decision questions from the shell.
- You want batch classification or scoring with calibrated probabilities kept out of the agent's context.

## How it works

The plugin bundles one skill, `decisions`, and a Node runner (`skills/decisions/scripts/decide.mjs`) that agents call from the shell. Requests go to OpenRouter's `POST /api/v1/decisions`; the default model is `~typesafe/jev-latest`, and other OpenRouter decision models such as GPT-6 Luna Decisions can be selected. Integration evidence: [`skills/decisions/scripts/decide.mjs`](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/scripts/decide.mjs).

## Get started

Install the plugin in Antigravity, set `OPENROUTER_API_KEY`, and follow the skill instructions. Live calls send your state to OpenRouter and may incur charges. Not run on the review host.

## Examples and demos

- Runner: [github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/scripts/decide.mjs](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/scripts/decide.mjs)
- Skill: [github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/SKILL.md](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/skills/decisions/SKILL.md)
- Project README: [github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/README.md](https://github.com/theJingqiZhou/decisions-plugin-agy/blob/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc/README.md)

## Limits and data handling

Unofficial community plugin, not affiliated with OpenRouter or TypeSafe. Jev is reached through OpenRouter rather than TypeSafe directly, and other decision models are supported.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit b90fbd2fe678](https://github.com/theJingqiZhou/decisions-plugin-agy/tree/b90fbd2fe6786eb322a7a03dbaf5b96699fa1fbc). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
