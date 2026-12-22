# n8n-nodes-decision-models

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

n8n community node that asks System One decision models (TypeSafe Jev, Jeff-1 or a custom server) yes/no, classify and rubric questions and returns typed probabilities to route on; also usable as an AI agent tool.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nicolaeser/n8n-nodes-decision-models) |
| Maintainer | [nicolaeser](https://github.com/nicolaeser). Independently curated. |
| Format | TypeScript n8n community node (MIT) |
| Requirements | Self-hosted n8n with community nodes enabled; a TypeSafe API key for Jev, or a local Jeff-1/custom server. Image and box questions are not supported yet. |
| License | [MIT](https://github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/LICENSE.md). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`nodes/DecisionModel/shared/baseUrl.ts`](https://github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/nodes/DecisionModel/shared/baseUrl.ts) at the pinned commit. |

## When to use

- You build n8n workflows that branch on typed Jev probabilities with If or Switch nodes.
- You want one node that works with TypeSafe Jev and with a local System One server.

## How it works

A Decision Model API credential selects the provider and base URL; the node calls `/v1/systemone` and `/v1/models`, batches several questions about one input into a request, and rejects URLs with embedded credentials or redirects. Integration evidence: [`nodes/DecisionModel/shared/baseUrl.ts`](https://github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/nodes/DecisionModel/shared/baseUrl.ts).

## Get started

```sh
# n8n: Settings > Community Nodes > Install
n8n-nodes-decision-models
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/nodes/DecisionModel/shared/baseUrl.ts](https://github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/nodes/DecisionModel/shared/baseUrl.ts)
- Project README: [github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/README.md](https://github.com/nicolaeser/n8n-nodes-decision-models/blob/4d0362f31adb773f27040e61ec907004967debd9/README.md)

## Limits and data handling

Workflow input text goes to the configured provider (TypeSafe by default) and may incur API charges; do not route sensitive data without checking the provider's terms.

## Review and maintenance

Reviewed **2026-12-22** (Europe/Sofia) at [commit 4d0362f31adb](https://github.com/nicolaeser/n8n-nodes-decision-models/tree/4d0362f31adb773f27040e61ec907004967debd9). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
