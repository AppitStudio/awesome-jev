# jev-harness-router by Joaquín Marcoff (one fast Jev call decides how an agent turn should run: model tier, effort, tools and skill)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

TypeScript library for agent harnesses: before a turn runs, one Jev call behind a hard deadline answers which skill applies, which tools are needed and how hard the turn is, and code derives the model tier and effort from that score, with cache, shortcut and fallback paths. The README reports 90.0% correct skill picks against 59.4% for a keyword baseline on 181 labelled turns (127 from the author's own Claude Code sessions). It ships CLIs to calibrate the deadline, route turns and chat.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JoacoMarc/jev-harness-router) |
| Maintainer | [Joaquín Marcoff (JoacoMarc)](https://github.com/JoacoMarc). Independently curated. |
| Format | npm library (TypeScript) + CLIs |
| Requirements | Node.js; a TypeSafe API key (plus a provider key such as Anthropic to run routed turns). |
| License | [MIT](https://github.com/JoacoMarc/jev-harness-router/blob/25d2b1601e5768e16b8ea23ccdb17bc1a3785146/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/JoacoMarc/jev-harness-router/blob/25d2b1601e5768e16b8ea23ccdb17bc1a3785146/src/jev.ts) at the pinned commit. |

## When to use

- Harness builders who want per-turn model, tool and skill routing without an LLM router call.
- Mismatch: harnesses with one model and few tools.

## How it works

`src/jev.ts` uses `TypeSafeClient` from `@typesafe-ai/sdk` to send the turn with the `Score`, `Choice` and `Noul` questions from `src/questions.ts` in one call; `src/router.ts` turns the answers into a route (`tier`, `model`, `effort`, `tools`, `skill`, `source`). Integration evidence: [`src/jev.ts`](https://github.com/JoacoMarc/jev-harness-router/blob/25d2b1601e5768e16b8ea23ccdb17bc1a3785146/src/jev.ts).

## Get started

Install from npm and describe your harness with `defineCatalog`, or clone to calibrate and try the CLIs.

```sh
npm install jev-harness-router
export TYPESAFE_API_KEY=...
# or from a clone:
git clone https://github.com/JoacoMarc/jev-harness-router && cd jev-harness-router
npm install && cp .env.example .env
npm run calibrate && npm run route
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/jev-harness-router](https://www.npmjs.com/package/jev-harness-router)

## Limits and data handling

Turn text goes to TypeSafe. Benchmarks are the author's labelled turns; the default deadline was fitted on one machine.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 25d2b1601e57](https://github.com/JoacoMarc/jev-harness-router/tree/25d2b1601e5768e16b8ea23ccdb17bc1a3785146). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
