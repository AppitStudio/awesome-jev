# Kriya by Juspay (TypeScript browser-automation library whose TaskAgent uses Jev to choose the next action)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A TypeScript library for teams building assistants inside web apps or driving a browser from Node. Its execution engine performs exact DOM actions; its TaskAgent observes the page, asks a typed decision provider for the next step, applies your policy and checks the outcome. The built-in provider is a TypeSafe adapter that answers Choice questions over offered operations, targets and value references, so the model never writes form text or JavaScript.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/juspay/kriya) |
| Maintainer | [juspay](https://github.com/juspay) (Juspay). Independently curated. |
| Format | npm library `@juspay/kriya` 2.2.0 (TypeScript; ESM, CJS and UMD) |
| Requirements | Node 22+ for the coordinator, a mounted DOM or an injected browser host, and a TypeSafe key for TaskAgent decisions (not needed for direct engine actions). |
| License | [MIT](https://github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/guide/typesafe.ts`](https://github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/src/guide/typesafe.ts) at the pinned commit. |

## When to use

- You are adding a goal-to-actions assistant to your own web app and want permissions, exact targets and checked outcomes.
- Mismatch: if you want a ready-made agent for arbitrary sites; the README says your app owns the browser session, permissions and approvals.

## How it works

`src/guide/typesafe.ts` is the built-in TypeSafe adapter: each step becomes Choice questions over the operations and targets Kriya offers, and a model's `DONE` must pass a completion gate. Custom providers are an extension point. Integration evidence: [`src/guide/typesafe.ts`](https://github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/src/guide/typesafe.ts).

## Get started

Install from npm and start with a direct engine action, then add TaskAgent with your key.

```sh
npm install @juspay/kriya
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example: [github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/examples/breeze-jev.mjs](https://github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/examples/breeze-jev.mjs)
- Configuration reference: [github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/docs/integration/configuration.md](https://github.com/juspay/kriya/blob/ebc1a5319a47a66b7c42defdd0dd7c190767242f/docs/integration/configuration.md)

## Limits and data handling

Page observations go to TypeSafe when TaskAgent is used. The README warns that provider confidence is not a calibrated probability of task success and that page text alone can't prove a durable write.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit ebc1a5319a47](https://github.com/juspay/kriya/tree/ebc1a5319a47a66b7c42defdd0dd7c190767242f). Inspected the README, LICENSE, `src/guide/typesafe.ts` and the examples at the pinned commit; npm shows `@juspay/kriya` 2.2.0 (MIT). Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
