# jive-connector-typesafe (Jive workflow connector that lets an organization's workflows classify text with Jev while the TypeSafe key stays sealed)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Connector for the Jive workflow platform, shipped as a Convex component: an organization connects one TypeSafe API key, and workflow steps ask a named `classifier` (bound to a model such as `jev-latest`) yes/no and choice questions. The key is sealed inside the component and never returned to workflows.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jive-sh/jive-connector-typesafe) |
| Maintainer | [jive-sh](https://github.com/jive-sh). Independently curated. |
| Format | Convex component (npm `jive-connector-typesafe` 0.1.2, TypeScript) |
| Requirements | A Jive server built on Convex 1.48+; a `CONNECTION_KEY` for sealing; a TypeSafe API key. |
| License | No LICENSE file (package.json declares MIT) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/component/typesafe.ts`](https://github.com/jive-sh/jive-connector-typesafe/blob/3368c557506bb138808d0a7f443f9865eec0716b/src/component/typesafe.ts) at the pinned commit. |

## When to use

- You run Jive and want workflows to use Jev as a text classifier without exposing the API key.
- Mismatch: anyone not on Jive; this is a platform connector, not a general SDK.

## How it works

The component checks the key by listing models (`GET /v1/models`), seals it, enforces the workflow's `classify` permission, maps the provider's `yesNo` questions to Jev `noul` questions, sends the long-context header when needed, and reports rate limits and outages as `unavailable`. Integration evidence: [`src/component/typesafe.ts`](https://github.com/jive-sh/jive-connector-typesafe/blob/3368c557506bb138808d0a7f443f9865eec0716b/src/component/typesafe.ts).

## Get started

Add the package and mount the component in your Jive server's `convex.config.ts` (see the README).

```sh
bun add jive-connector-typesafe
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example Convex app: [github.com/jive-sh/jive-connector-typesafe/tree/3368c557506bb138808d0a7f443f9865eec0716b/example](https://github.com/jive-sh/jive-connector-typesafe/tree/3368c557506bb138808d0a7f443f9865eec0716b/example)
- npm: [www.npmjs.com/package/jive-connector-typesafe](https://www.npmjs.com/package/jive-connector-typesafe)
- Jive: [jive.sh](https://jive.sh)

## Limits and data handling

No LICENSE file in the repository (the npm manifest says MIT), so no open-source license is granted by the repo itself. The README notes TypeSafe keys have no scopes, so the connected key can run any model billed to the account until you delete it in the TypeSafe console.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 3368c557506b](https://github.com/jive-sh/jive-connector-typesafe/tree/3368c557506bb138808d0a7f443f9865eec0716b). Inspected the README, package manifest and `src/component/` at the pinned commit; the connector was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
