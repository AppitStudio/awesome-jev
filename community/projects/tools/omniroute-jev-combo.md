# OmniRoute jev combo strategy (open-source AI gateway where Jev picks which of your ranked models runs each request)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

OmniRoute is an MIT AI gateway: one OpenAI-compatible endpoint for hundreds of providers, with routing, quota-aware fallback and caching. Its `jev` combo strategy lets you order the targets yourself, then one TypeSafe System One `choice` call per request admits the winner plus up to four fallbacks; optional routing instructions tell Jev when to pick each model. A missing key, timeout or low confidence falls back to your order. The gateway also exposes `POST /v1/systemone`, which can serve TypeSafe Jev, Cloudflare Workers AI decision models or local Ollama ones.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cheaper-inference/OmniRoute) |
| Maintainer | [Diego Souza (diegosouzapw)](https://github.com/diegosouzapw) and contributors, [cheaper-inference](https://github.com/cheaper-inference). Independently curated. |
| Format | Self-hosted gateway (Node.js/TypeScript) |
| Requirements | A running OmniRoute install; a TypeSafe API key; the `COMBO_JEV_STRATEGY_ENABLED` feature flag turned on. |
| License | [MIT](https://github.com/cheaper-inference/OmniRoute/blob/e7f03873404ab0eeee17cd15349e1fde0a118712/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/GitTrend0x/status/2128482035522064806)). |
| Jev evidence | [`open-sse/services/combo/jevStrategy.ts`](https://github.com/cheaper-inference/OmniRoute/blob/e7f03873404ab0eeee17cd15349e1fde0a118712/open-sse/services/combo/jevStrategy.ts) at the pinned commit. |

## When to use

- Teams already routing across several LLM providers who want a per-request pick instead of a fixed order.
- Mismatch: single-provider setups; there is nothing for Jev to choose between.

## How it works

`open-sse/services/combo/jevStrategy.ts` is the pure judge (probability floor 0.15, confidence floor 0.65, at most 4 admitted); `open-sse/services/combo/jevAsk.ts` and `open-sse/services/typesafe/systemOne.ts` send the request excerpt and options to `/v1/systemone`. The flag is off by default, so a stored key alone sends no traffic. Integration evidence: [`open-sse/services/combo/jevStrategy.ts`](https://github.com/cheaper-inference/OmniRoute/blob/e7f03873404ab0eeee17cd15349e1fde0a118712/open-sse/services/combo/jevStrategy.ts).

## Get started

Install OmniRoute, create a combo, choose the `jev` strategy and enable the flag.

```sh
# install and run OmniRoute: see https://github.com/cheaper-inference/OmniRoute#readme
export COMBO_JEV_STRATEGY_ENABLED=true
# dashboard: Combos -> new combo -> strategy: jev -> order targets, add TypeSafe key
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Routing docs: [github.com/cheaper-inference/OmniRoute/blob/main/docs/routing/AUTO-COMBO.md](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/routing/AUTO-COMBO.md)
- Changelog: [github.com/cheaper-inference/OmniRoute/blob/main/CHANGELOG.md](https://github.com/cheaper-inference/OmniRoute/blob/main/CHANGELOG.md)

## Limits and data handling

With the strategy on, an excerpt of the latest user message goes to TypeSafe on each request (the combo editor shows a privacy note); TypeSafe calls are billed to your key. Large, fast-moving project: check the changelog for current behaviour.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit e7f03873404a](https://github.com/cheaper-inference/OmniRoute/tree/e7f03873404ab0eeee17cd15349e1fde0a118712). Inspected the README, LICENSE, CHANGELOG and the jev combo files (`jevStrategy.ts`, `jevAsk.ts`, `services/typesafe/systemOne.ts`) in a sparse checkout at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
