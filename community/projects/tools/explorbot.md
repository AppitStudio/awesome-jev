# Explorbot by Testomat.io (vibe-testing agent that explores web apps, finds bugs and writes tests; Jev as its optional decision model)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

AI agent for exploratory testing of web applications: point it at a URL and it clicks around, fills forms, reports what it finds and turns discoveries into tests you can keep. An optional decision model answers narrow yes/no and pick-one questions at built-in decision points and through a `judge` tool for its Tester and Pilot agents, acting only above a confidence threshold (0.7 by default); TypeSafe's Jev is supported through TypeSafe's API or OpenRouter, alongside OpenAI, Google and Cloudflare decision models. Source available under the Elastic License 2.0; on npm as `explorbot`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/testomatio/explorbot) |
| Maintainer | [Testomat.io (testomatio)](https://github.com/testomatio). Independently curated. |
| Format | npm CLI (`explorbot`, TypeScript) |
| Requirements | Node.js or Bun; keys for the main AI provider; for Jev, a `TYPESAFE_API_KEY` or `OPENROUTER_API_KEY`. |
| License | [Elastic-2.0 (source available)](https://github.com/testomatio/explorbot/blob/5f82b22a11d234584e9d4ab9484f8dc005d92cc9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/davert/status/2128725016942465284)). |
| Jev evidence | [`src/ai/judge-provider.ts`](https://github.com/testomatio/explorbot/blob/5f82b22a11d234584e9d4ab9484f8dc005d92cc9/src/ai/judge-provider.ts) at the pinned commit. |

## When to use

- QA teams who want an agent to explore a web app and draft tests, with cheap decisions for narrow choices.
- Mismatch: navigation by Jev alone; the author notes Jev is for shortcuts, and the main browsing still needs an LLM.

## How it works

`src/ai/judge-provider.ts` loads the decision model through the Vercel AI SDK, using `@ai-sdk/typesafe-ai`'s `createTypeSafeAi(...).decisionModel(...)` for the `typesafe` provider or OpenRouter's `typesafe/jev-1.13`; the decision points and judge tool call it with the state and one closed question. Integration evidence: [`src/ai/judge-provider.ts`](https://github.com/testomatio/explorbot/blob/5f82b22a11d234584e9d4ab9484f8dc005d92cc9/src/ai/judge-provider.ts).

## Get started

Set your main model, add a Jev decision model in the config and start it against your app.

```sh
npx explorbot start https://your-app.com
# explorbot.config: ai.decisionModel = { provider: 'typesafe', model: 'jev-latest' }
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Providers and decision model docs: [github.com/testomatio/explorbot/blob/main/docs/basics/providers.md](https://github.com/testomatio/explorbot/blob/main/docs/basics/providers.md)
- npm: [www.npmjs.com/package/explorbot](https://www.npmjs.com/package/explorbot)

## Limits and data handling

Page state and questions go to the configured providers. Elastic License 2.0 is source available, not OSI open source: it restricts offering the software as a managed service.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 5f82b22a11d2](https://github.com/testomatio/explorbot/tree/5f82b22a11d234584e9d4ab9484f8dc005d92cc9). Inspected the README, LICENSE and `src/ai/judge-provider.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
