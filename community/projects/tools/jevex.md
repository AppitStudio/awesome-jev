# jevex by Marcel Bilski (Convex component that keeps an indexed table of Jev answers about your rows)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Convex component that builds a semantic index over your tables: you write plain-English questions about a table ("is this a bug report?", "is this customer about to leave?") as Jev `choice`, `noul` and `score` questions, jevex asks Jev whenever a row changes and stores the answers in an indexed table, and your queries filter and sort by them like any number column, live, without a model call at read time.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mbilskilets/jevex) |
| Maintainer | [Marcel Bilski (mbilskilets)](https://github.com/mbilskilets). Independently curated. |
| Format | npm package `@mbilskilets/jevex` (Convex component, TypeScript) |
| Requirements | A Convex app and one Jev route: `TYPESAFE_API_KEY`, `OPENROUTER_API_KEY`, `AI_GATEWAY_API_KEY` (Vercel), or the Convex AI Gateway on cloud deployments (`JEV_PROVIDER=convex`, no key). No offline mode. |
| License | [MIT](https://github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/component/provider.ts`](https://github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/src/component/provider.ts) at the pinned commit. |

## When to use

- Adding meaning-based filters and sorts ("likely to churn", "is a bug") to Convex tables without calling a model on every read.
- Mismatch: apps not on Convex, or data that cannot be sent to a hosted Jev provider (there is no offline mode).

## How it works

`src/component/provider.ts` picks the Jev provider from whichever key is set (TypeSafe `jev-latest`, Vercel, OpenRouter or Convex gateway) and `src/component/batch.ts` sends changed rows in batches; answers land in an indexed table that `src/client/index.ts` queries (`top`, filters). Integration evidence: [`src/component/provider.ts`](https://github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/src/component/provider.ts).

## Get started

Install the package, register the component with a key, then define an index of questions over a table.

```sh
npm install @mbilskilets/jevex
npx convex env set TYPESAFE_API_KEY <your key>
# convex/convex.config.ts: app.use(jevex, { env: { TYPESAFE_API_KEY: app.env.TYPESAFE_API_KEY } })
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (install, providers, defining an index): [github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/README.md](https://github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/README.md)
- Example app: [github.com/mbilskilets/jevex/tree/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/example](https://github.com/mbilskilets/jevex/tree/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/example)
- Batching: [github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/src/component/batch.ts](https://github.com/mbilskilets/jevex/blob/f54c5085997a80cdfa9d871fdb80699f70c9cc1f/src/component/batch.ts)

## Limits and data handling

Row fields you put in `state` are sent to the chosen Jev provider whenever a row changes, and those calls are billed by that provider (or on your Convex bill for the Convex gateway). npm version 0.1.2 on the review date.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit f54c5085997a](https://github.com/mbilskilets/jevex/tree/f54c5085997a80cdfa9d871fdb80699f70c9cc1f). Inspected the README, LICENSE and `src/component/provider.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
