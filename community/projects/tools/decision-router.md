# decision-router

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Zero-dependency TypeScript client and CLI for Decisions APIs across Google, Vertex AI, OpenAI, TypeSafe, OpenRouter and a local Laya provider, with typed noul, choice and score questions over text, JSON or labeled images.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/MizuRyu/decision-router) |
| Maintainer | [MizuRyu](https://github.com/MizuRyu). Independently curated. |
| Format | TypeScript library and CLI for Node.js 24+, MIT |
| Requirements | Node.js 24+; the API key of the provider you call. |
| License | [MIT](https://github.com/MizuRyu/decision-router/blob/ddda7d5719441bd4cb36054ab817413c8751ff38/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/providers/catalog.ts](https://github.com/MizuRyu/decision-router/blob/ddda7d5719441bd4cb36054ab817413c8751ff38/src/providers/catalog.ts) at the pinned commit. |

## When to use

- You want one typed client for several decision-model APIs including TypeSafe Jev.
- You want to inspect decision requests offline before sending them.

## How it works

You pick a provider factory and pass named questions; the client converts them to that provider's request and returns typed answers. src/providers/catalog.ts maps the typesafe provider to `https://api.typesafe.ai/v1/systemone` with default model jev-latest, and OpenRouter to typesafe/jev-1.14. Integration evidence: [src/providers/catalog.ts](https://github.com/MizuRyu/decision-router/blob/ddda7d5719441bd4cb36054ab817413c8751ff38/src/providers/catalog.ts) at the pinned commit.

## Get started

```sh
pnpm install --frozen-lockfile
pnpm build
node dist/cli.js providers list
```

preview() inspects a request offline. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/MizuRyu/decision-router/blob/ddda7d5719441bd4cb36054ab817413c8751ff38/README.md)
- Jev integration: [src/providers/catalog.ts](https://github.com/MizuRyu/decision-router/blob/ddda7d5719441bd4cb36054ab817413c8751ff38/src/providers/catalog.ts)

## Limits and data handling

TypeSafe is one of several providers. Provider limits differ, for example on images and score levels. Requests go to the chosen provider, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit ddda7d571944](https://github.com/MizuRyu/decision-router/tree/ddda7d5719441bd4cb36054ab817413c8751ff38). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
