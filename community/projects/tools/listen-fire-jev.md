# listen-fire JEV module (@lf/jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

listen-fire module that exposes TypeSafe Jev as two classifier plugins, `jev.score` for yes/no probabilities and `jev.classify` for picking one label, for use inside listen-fire programs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/listen-fire/jev) |
| Maintainer | [listen-fire](https://github.com/listen-fire). Independently curated. |
| Format | listen-fire module (WebAssembly component, also published as npm package `@listen-fire/jev`; Apache-2.0) |
| Requirements | listen-fire runtime, and a TypeSafe API key stored as a module credential. |
| License | [Apache-2.0](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`modules/jev/client.ts`](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/client.ts) at the pinned commit. |

## When to use

- You write listen-fire programs and want Jev judgments such as scoring or labelling emails.
- You want Jev calls packaged as a sandboxed module with declared network reach.

## How it works

The module declares that it may reach `api.typesafe.ai`. `jev.score(subject, question)` maps to a Jev noul question and returns 0 to 1; `jev.classify(subject, labels, question)` maps to a choice question and returns a label and confidence. The client posts to the System One endpoint. Integration evidence: [`modules/jev/client.ts`](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/client.ts).

## Get started

```sh
listen-fire add ghcr.io/listen-fire/jev@0.12.15
listen-fire connect @lf/jev
listen-fire credential add --module @lf/jev typesafe
```

Until the modules list records the release, add it by address as above. Live calls send subject text to TypeSafe and may incur charges. Not installed on the review host.

## Examples and demos

- Module README: [github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/README.md](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/README.md)
- Jev client: [github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/client.ts](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/modules/jev/client.ts)
- Project README: [github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/README.md](https://github.com/listen-fire/jev/blob/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d/README.md)

## Limits and data handling

Requires the listen-fire runtime. The module can send request content to TypeSafe.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit b0185b7f0f94](https://github.com/listen-fire/jev/tree/b0185b7f0f94fbe91ba9cee6804de415e2d50d0d). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
