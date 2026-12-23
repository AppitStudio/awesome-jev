# Moguri Decision (@moguri-dev/decision)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Experimental provider-agnostic TypeScript decision engine for routing LLM workflows (Single, Cascade, Critique, Council) with typed-provider adapters for TypeSafe Jev, Laya, and OpenAI Decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/moguri-dev/moguri-decision) |
| Maintainer | [moguri-dev](https://github.com/moguri-dev). Independently curated. |
| Format | TypeScript / Node.js decision-routing package (MIT) |
| Requirements | Node.js 26 (per README badge), GitHub Packages registry config for `@moguri-dev/decision`, and an API key for TypeSafe Jev or another supported decision provider. |
| License | [MIT](https://github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/LICENSE.md). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/typed-providers.ts`](https://github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/src/typed-providers.ts) at the pinned commit. |

## When to use

- You want a TypeScript policy-validated routing layer that uses a fast decision model like Jev to pick which LLM workflow, model, and effort level handles each request.
- You want to treat model routing output as untrusted advice validated against strict policy constraints before execution.

## How it works

Given a request and routing preference (Balanced, Savings, Performance, or Dynamic), `@moguri-dev/decision` builds an eligible model pool from policy, queries a typed decision provider (`src/typed-providers.ts`, supporting TypeSafe Jev `/v1/systemone`, Laya, and OpenAI Decisions), and strictly validates the returned routing plan before running it. Integration evidence: [`src/typed-providers.ts`](https://github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/src/typed-providers.ts).

## Get started

```sh
echo "@moguri-dev:registry=https://npm.pkg.github.com" >> .npmrc
npm install --save-exact @moguri-dev/decision
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/src/typed-providers.ts](https://github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/src/typed-providers.ts)
- Project README: [github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/README.md](https://github.com/moguri-dev/moguri-decision/blob/49d331d3ab15c52aa70ac03c9765c4b0327c52e6/README.md)

## Limits and data handling

Explicitly marked experimental by the maintainer; targets Node.js 26. Request metadata/text sent to the decision provider may incur API charges; install and live calls were not run on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 49d331d3ab15](https://github.com/moguri-dev/moguri-decision/tree/49d331d3ab15c52aa70ac03c9765c4b0327c52e6). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
