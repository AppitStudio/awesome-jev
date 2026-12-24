# e2e-system-one

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Sample issue-tracker app tested end to end by the e2e framework, where TypeSafe Jev picks each browser operation and target and judges assertions, with a small text model writing field values.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/e2e-inc/e2e-system-one) |
| Maintainer | [e2e-inc](https://github.com/e2e-inc). Independently curated. |
| Format | TypeScript sample app and end-to-end test suite (MIT) |
| Requirements | Node.js, pnpm, Chromium via e2e, and a Vercel AI Gateway key for Jev (`typesafe-ai/jev`) and the text model. |
| License | [MIT](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`e2e.config.ts`](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/e2e.config.ts) at the pinned commit. |

## When to use

- You want to see decision-model-driven browser testing instead of an LLM agent.
- You want to compare gated, escalated and LLM agent configurations on the same tests.

## How it works

Tests are `agent.act` goals checked with locators and `agent.assert`. The default agent uses `@e2e-dev/decision`: Jev chooses each operation and target from the page's semantic tree and judges assertions and step completion, while GPT-6 Luna Fast writes field values. Both go through the Vercel AI Gateway; vision stays off. `decisionFilter()` skips tests a change cannot affect. Integration evidence: [`e2e.config.ts`](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/e2e.config.ts).

## Get started

```bash
pnpm install
pnpm dev
pnpm exec e2e-web install chromium
pnpm test:e2e
```

Live test runs call the AI Gateway and may incur charges. Not run on the review host.

## Examples and demos

- Agent configuration: [github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/e2e.config.ts](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/e2e.config.ts)
- Environment example: [github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/.env.example](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/.env.example)
- Project README: [github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/README.md](https://github.com/e2e-inc/e2e-system-one/blob/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b/README.md)

## Limits and data handling

Sample project from the e2e vendor. The escalation agent reruns low-confidence decisions on another decision model and bills both. Screenshots are not used with decision models.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit c61c3d798442](https://github.com/e2e-inc/e2e-system-one/tree/c61c3d7984427d44dc3ac2a6942ae69ca9ee1f8b). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
