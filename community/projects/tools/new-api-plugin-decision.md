# Decision (New API Plugin)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Universal New API task plugin providing N×N protocol translation across TypeSafe System One (Jev), OpenAI Decisions, Gemini Decisions, Vercel Evaluation, OpenRouter, and Databricks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yiyinfaith/new-api-plugin-decision) |
| Maintainer | [yiyinfaith](https://github.com/yiyinfaith). Independently curated. |
| Format | New API JavaScript task plugin with Decision IR protocol bridge (AGPL-3.0) |
| Requirements | New API rc.50+ (Task Plugin type 61) and upstream provider API keys (TypeSafe, OpenRouter, Gemini, OpenAI, etc.). |
| License | [AGPL-3.0](https://github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/systemone.js`](https://github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/systemone.js) at the pinned commit. |

## When to use

- You run a self-hosted New API gateway and want to route TypeSafe System One (Jev) and other decision-model dialects through one billing and channel layer.
- You need bidirectional conversion between System One (`noul`, `choice`, `score`, `box`, images, multipart) and other vendor decision protocols.

## How it works

Translates incoming client requests into a unified Decision IR (`src/ir.js`) and back out to the configured upstream protocol (`src/systemone.js` implements TypeSafe System One and its dialects), declaring 200+ decision model IDs including Jev with real-usage token accounting. Integration evidence: [`src/systemone.js`](https://github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/systemone.js).

## Get started

Import `plugin.js` via URL in New API (Task Plugin type 61), configure an upstream channel with protocol `systemone`, and select Jev models.

```sh
git clone https://github.com/yiyinfaith/new-api-plugin-decision.git
cd new-api-plugin-decision
npm test
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- TypeSafe System One protocol adapter: [github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/systemone.js](https://github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/systemone.js)
- Plugin entry point: [github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/plugin.js](https://github.com/yiyinfaith/new-api-plugin-decision/blob/1f5bc95550f9e53d090f7a593f17d7723482442a/src/plugin.js)

## Limits and data handling

Licensed under AGPL-3.0 (strong network copyleft); review AGPL terms before deploying in hosted services. Primary README is in Chinese; requires New API rc.50+.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 1f5bc95550f9](https://github.com/yiyinfaith/new-api-plugin-decision/tree/1f5bc95550f9e53d090f7a593f17d7723482442a). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
