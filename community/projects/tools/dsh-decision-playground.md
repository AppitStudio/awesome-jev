# Decision Playground (决策台) by zswx-1 (a DeepSeek Harness plugin with a side panel and a `decision_run` agent tool for Jev and other System One providers)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Chinese-language plugin for the DeepSeek Harness (DSH) desktop app. A right-sidebar panel lets you write a state, add noul, choice and score question cards and see probability bars, confidence, usage, latency and retries; a `decision_run` tool lets the DSH agent make the same request. Jev (TypeSafe) and Clef (Cloudflare) ship as presets, custom System One-compatible endpoints can be added, and keys stay in DSH's credential store.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zswx-1/decision-playground) |
| Maintainer | [zswx-1](https://github.com/zswx-1). Independently curated. |
| Format | DSH plugin (Cordis bundle, JavaScript) |
| Requirements | DeepSeek Harness desktop (developed on 0.2.2-rc.5) and a TypeSafe key for Jev (`jev-latest` or `jev-1.14.0`), or another provider's key. |
| License | [MIT](https://github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`index.js`](https://github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/index.js) at the pinned commit. |

## When to use

- DSH users who want to try typed Jev questions by hand or let their agent call a decision model without writing an integration.
- Mismatch: anyone not using DeepSeek Harness; the documentation is in Chinese.

## How it works

`index.js` registers the `decision_run` tool and the `/api/decision-playground/run` route and defaults the Jev provider to `jev-latest` at `https://api.typesafe.ai/v1/systemone`; requests and normalised answers are the same for the panel and the agent. Integration evidence: [`index.js`](https://github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/index.js).

## Get started

In DSH, open Plugins → Add plugin and pick the repository folder (or add it with the DSH CLI), restart the host, then open 决策台 from the sidebar's + list and save a provider key.

```sh
git clone https://github.com/zswx-1/decision-playground
# DSH: Plugins -> Add plugin -> select decision-playground/
# or: dsh plugin --profile web add "file:/path/to/decision-playground"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Provider table and tool schema: [github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/README.md](https://github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/README.md)
- Design detail: [github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/docs/DETAIL.md](https://github.com/zswx-1/decision-playground/blob/8a67f616efb60d3675a32b58d10143efbfe0d051/docs/DETAIL.md)

## Limits and data handling

State text and questions go to the selected provider. Errors show localised messages and stable codes rather than the provider's raw text. Built and checked against one DSH release candidate.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 8a67f616efb6](https://github.com/zswx-1/decision-playground/tree/8a67f616efb60d3675a32b58d10143efbfe0d051). Inspected the README, the MIT LICENSE, `index.js` and `docs/DETAIL.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
