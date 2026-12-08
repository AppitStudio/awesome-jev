# dsh-iui by zengwenliang416 (an Intelligent UI plugin for DeepSeek Harness where Jev picks the card component for each content block; Chinese docs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A pure plugin for DeepSeek Harness that lets the model attach structured content blocks (summary, comparison, calculator, calendar and more: 25 block types, 57 component variants) to an answer; the plugin validates each block against a schema and cross-field rules, returns path-level errors for the model to fix, and renders the result as interactive cards in a sandboxed iframe (React 19 + Astryx, CSP blocks all network requests). When TypeSafe Jev is configured, Jev chooses which component shows each block (for example bar, line, area or scatter for a chart); without Jev, or when its confidence is low, fixed rules decide.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zengwenliang416/dsh-iui) |
| Maintainer | [zengwenliang416](https://github.com/zengwenliang416). Independently curated. |
| Format | DeepSeek Harness plugin (TypeScript, npm `@zengwenliang416/dsh-iui`) |
| Requirements | DeepSeek Harness; optionally a TypeSafe API key to let Jev pick components. |
| License | [MIT](https://github.com/zengwenliang416/dsh-iui/blob/6b2114ad6b79526b4778caeb811c6c28cee3ca56/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/index.ts`](https://github.com/zengwenliang416/dsh-iui/blob/6b2114ad6b79526b4778caeb811c6c28cee3ca56/src/index.ts) at the pinned commit. |

## When to use

- DeepSeek Harness users who want answers rendered as validated interactive cards.
- Mismatch: other agent hosts; Jev is optional and only picks the component.

## How it works

`src/index.ts` declares the optional `jev` config with endpoint `https://api.typesafe.ai/v1/systemone` and model `jev-latest`, and passes it to the component chooser only when an API key is set; otherwise rules choose. Integration evidence: [`src/index.ts`](https://github.com/zengwenliang416/dsh-iui/blob/6b2114ad6b79526b4778caeb811c6c28cee3ca56/src/index.ts).

## Get started

Add the plugin to a DeepSeek Harness profile, then optionally add your TypeSafe key in its config.

```sh
dsh plugin --profile <profile> add @zengwenliang416/dsh-iui
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tests: [github.com/zengwenliang416/dsh-iui/tree/6b2114ad6b79526b4778caeb811c6c28cee3ca56/tests](https://github.com/zengwenliang416/dsh-iui/tree/6b2114ad6b79526b4778caeb811c6c28cee3ca56/tests)
- Sandbox renderer: [github.com/zengwenliang416/dsh-iui/tree/6b2114ad6b79526b4778caeb811c6c28cee3ca56/island](https://github.com/zengwenliang416/dsh-iui/tree/6b2114ad6b79526b4778caeb811c6c28cee3ca56/island)

## Limits and data handling

With Jev configured, block content and candidate components are sent to TypeSafe. Card interaction state is stored in the browser per session.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 6b2114ad6b79](https://github.com/zengwenliang416/dsh-iui/tree/6b2114ad6b79526b4778caeb811c6c28cee3ca56). Inspected the README, LICENSE and `src/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
