# judgy by feuerstein (tiny zero-dependency TypeScript router that asks Jev and other decision models the same typed questions)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Small TypeScript library (npm `judgy`, 0.1.0) for System 1 decision models. You build a context, declare typed questions (`bool`, `choice`, `score`) and run them in one request; answers come back typed with their probabilities, and failures come back as values instead of exceptions. The same `run` works against Jev, OpenAI's GPT Luna decisions, Google's Gemini decisions and Cloudflare's Clef, each a plain `fetch` with no vendor SDK, so switching provider is one line.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/feuersteiner/judgy) |
| Maintainer | [feuerstein (feuersteiner)](https://github.com/feuersteiner). Independently curated. |
| Format | TypeScript library (npm `judgy`) |
| Requirements | Node.js or Bun; a TypeSafe API key for Jev (or keys for the other providers). |
| License | [MIT](https://github.com/feuersteiner/judgy/blob/27e9931722e5f9e584b2b7b362f69fb9ab19c90d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/jev/index.ts`](https://github.com/feuersteiner/judgy/blob/27e9931722e5f9e584b2b7b362f69fb9ab19c90d/src/providers/jev/index.ts) at the pinned commit. |

## When to use

- TypeScript developers who want typed decision-model answers and the option to compare Jev with other providers.
- Mismatch: generative LLM calls; it only covers decision models.

## How it works

`src/providers/jev/index.ts` maps the typed questions to Noul, Choice and Score questions and posts them to `https://api.typesafe.ai/v1/systemone` (`jev-latest` by default), then parses the answers back into typed values. Integration evidence: [`src/providers/jev/index.ts`](https://github.com/feuersteiner/judgy/blob/27e9931722e5f9e584b2b7b362f69fb9ab19c90d/src/providers/jev/index.ts).

## Get started

Install from npm and ask one question.

```sh
npm install judgy
# in code: createJudgy().jev(process.env.TYPESAFE_AI_API_KEY, 'jev-latest')
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/judgy](https://www.npmjs.com/package/judgy)

## Limits and data handling

Context text goes to the provider you choose. Early release (0.1.0).

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 27e9931722e5](https://github.com/feuersteiner/judgy/tree/27e9931722e5f9e584b2b7b362f69fb9ab19c90d). Inspected the README, LICENSE and `src/providers/jev/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
