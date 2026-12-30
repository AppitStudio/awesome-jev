# SillyTavern-NGB-Jev

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

SillyTavern extension that uses Jev to detect roleplay replies that control the user's character, and can log, nudge or reroll them.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev) |
| Maintainer | [xiaoxiaoyu589-dev](https://github.com/xiaoxiaoyu589-dev). Independently curated. |
| Format | SillyTavern extension (JavaScript) |
| Requirements | SillyTavern 1.12.0 or later; a TypeSafe or compatible decision-model endpoint and, where required, an API key. |
| License | [MIT](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/blob/0b211234ca781e962b37018182742ff399be9970/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/client.js](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/blob/0b211234ca781e962b37018182742ff399be9970/src/client.js) at the pinned commit. |

## When to use

- You write or play collaborative roleplay and want to preserve control over your own character.
- You want to log and compare boundary violations in roleplay conversations.

## How it works

When enabled, the extension asks Jev about four kinds of boundary crossing: writing the user's dialogue or actions, deciding physical outcomes, asserting feelings, and making choices for the user. Depending on the threshold and mode, it only records the result, adds a correction to the next prompt, or rerolls the reply as a new swipe. Results are shown as badges and can be exported as JSONL, JSON or CSV. Integration evidence: [src/client.js](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/blob/0b211234ca781e962b37018182742ff399be9970/src/client.js) at the pinned commit.

## Get started

In SillyTavern open Extensions → Install Extension and enter `https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev`, then reload. Type /ngb to open the control panel and check the API settings. The default preset points to a third-party compatible endpoint; change it to TypeSafe or another provider you trust before entering a key. Direct TypeSafe access uses SillyTavern's /proxy/ and requires enableCorsProxy: true. Enable automatic judging or run /ngb-judge.

Not run on the review host.

## Examples and demos

- README.en.md: [README.en.md](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/blob/0b211234ca781e962b37018182742ff399be9970/README.en.md)
- Jev integration: [src/client.js](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/blob/0b211234ca781e962b37018182742ff399be9970/src/client.js)

## Limits and data handling

Judging sends the latest reply, the user's message, recent chat history and character context to the configured endpoint. API keys are stored in SillyTavern's settings.json. The author states that this works only at the text and prompt layer and cannot guarantee that violations are prevented. Automatic rerolls use additional model calls.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 0b211234ca78](https://github.com/xiaoxiaoyu589-dev/SillyTavern-NGB-Jev/tree/0b211234ca781e962b37018182742ff399be9970). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
