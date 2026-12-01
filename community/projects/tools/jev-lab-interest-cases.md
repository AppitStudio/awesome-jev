# Jev Lab by liangruibupt (Chinese learning path and web app with 13 runnable Jev scenarios, each showing the raw question, probabilities, latency and cost next to an LLM baseline)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Learning material plus a runnable web app that walks through 13 scenarios in order: the three primitives, ticket triage with confidence routing, Jev vs Claude consistency, a guardrail and model router in front of Claude, citation checking, line-level semantic search, a RAG passage gatekeeper, smart-home commands, rubric grading, patient-message triage, announcement materiality, VPP dispatch notices and a semantic music box. Each scenario shows the request sent to Jev, the probabilities, latency and cost, and an LLM cost baseline; some combine Jev with Claude on AWS Bedrock. Chinese README; AWS deployment notes included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/liangruibupt/jev-interest-cases) |
| Maintainer | [liangruibupt](https://github.com/liangruibupt). Independently curated. |
| Format | TypeScript monorepo (Node server + Vite web app) |
| Requirements | Node.js; a TypeSafe API key; AWS credentials for the Bedrock (Claude) scenarios. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/src/lib/jev.ts`](https://github.com/liangruibupt/jev-interest-cases/blob/11327c1998eb512f21ded9b4b23fd831ee109fc6/server/src/lib/jev.ts) at the pinned commit. |

## When to use

- Developers learning Jev patterns who want to see real requests, probabilities and costs side by side.
- Mismatch: a production component; these are teaching scenarios.

## How it works

`server/src/lib/jev.ts` calls `systemOne` through the official `@typesafe-ai/sdk` TypeSafeClient and records a trace of each request and response for the UI. Integration evidence: [`server/src/lib/jev.ts`](https://github.com/liangruibupt/jev-interest-cases/blob/11327c1998eb512f21ded9b4b23fd831ee109fc6/server/src/lib/jev.ts).

## Get started

Install, add your keys, check the environment, then start the dev servers.

```sh
git clone https://github.com/liangruibupt/jev-interest-cases && cd jev-interest-cases
npm install && cp .env.example .env   # TYPESAFE_API_KEY, AWS profile
npm run check-env
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Learning path table (README, Chinese): [github.com/liangruibupt/jev-interest-cases#readme](https://github.com/liangruibupt/jev-interest-cases#readme)

## Limits and data handling

Scenario inputs go to TypeSafe, and to Anthropic through AWS Bedrock where Claude is used. Cost multiples in the README are the author's measurements. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 11327c1998eb](https://github.com/liangruibupt/jev-interest-cases/tree/11327c1998eb512f21ded9b4b23fd831ee109fc6). Inspected the README, licence status (no licence file) and `server/src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
