# ByteChef TypeSafe AI component (Jev Noul, Choice, Score and guardrail steps in ByteChef workflows, plus a ticket-triage template)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Component for ByteChef, the open-source workflow automation and AI agent platform: one connection (API key and base URL) and four actions, Noul, Choice, Score and Ask Questions, that return Jev's answers with probabilities and confidence, so a workflow can branch on how sure Jev is. It also adds a Jev input guardrail and output guardrail for AI agents and a Jev document filter and reranker for RAG pipelines. A "Triage support tickets with Jev" template routes tickets only when Jev is confident and sends the rest to a person. The base URL can point at a self-hosted System One server.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bytechefhq/bytechef) |
| Maintainer | [ByteChef (bytechefhq)](https://github.com/bytechefhq). Independently curated. |
| Format | ByteChef workflow component (Java, Spring AI) |
| Requirements | A ByteChef instance (self-hosted or cloud); a TypeSafe API key. |
| License | [Apache-2.0](https://github.com/bytechefhq/bytechef/blob/3c01fdc73f0f5003e99bd2a8762840a9280ea143/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/libs/modules/components/ai/typesafe/src/main/java/com/bytechef/component/ai/typesafe/TypeSafeComponentHandler.java`](https://github.com/bytechefhq/bytechef/blob/3c01fdc73f0f5003e99bd2a8762840a9280ea143/server/libs/modules/components/ai/typesafe/src/main/java/com/bytechef/component/ai/typesafe/TypeSafeComponentHandler.java) at the pinned commit. |

## When to use

- Workflow builders who want routing and guardrail steps that branch on Jev's confidence instead of a bare label.
- Mismatch: code-first apps; call the TypeSafe SDK directly.

## How it works

`TypeSafeComponentHandler.java` registers the connection, actions and cluster elements; the `util/` classes build the requests and post them to `POST /v1/systemone` on the configured base URL (TypeSafe by default). Integration evidence: [`server/libs/modules/components/ai/typesafe/src/main/java/com/bytechef/component/ai/typesafe/TypeSafeComponentHandler.java`](https://github.com/bytechefhq/bytechef/blob/3c01fdc73f0f5003e99bd2a8762840a9280ea143/server/libs/modules/components/ai/typesafe/src/main/java/com/bytechef/component/ai/typesafe/TypeSafeComponentHandler.java).

## Get started

Add a TypeSafe AI connection with your key in ByteChef, then use the actions or import the triage template.

```sh
# In ByteChef: Connections -> TypeSafe AI -> paste your TypeSafe API key
# Workflow editor: add TypeSafe AI -> Noul | Choice | Score | Ask Questions
# Branch on e.g. ${typesafe_1.answers.department.confidence} >= 0.6
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- ByteChef blog post: [dev.to/bytechef/stop-routing-on-the-label-confidence-based-ticket-triage-with-typesafe-jev-and-bytechef-31d9](https://dev.to/bytechef/stop-routing-on-the-label-confidence-based-ticket-triage-with-typesafe-jev-and-bytechef-31d9)
- Component reference: [docs.bytechef.io/reference/components/typesafe_v1](https://docs.bytechef.io/reference/components/typesafe_v1)

## Limits and data handling

Workflow data you pass goes to TypeSafe (or the server set as base URL). The component sits outside ByteChef's `ee/` folders, which use a separate enterprise licence; the rest of the repo is Apache-2.0.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 3c01fdc73f0f](https://github.com/bytechefhq/bytechef/tree/3c01fdc73f0f5003e99bd2a8762840a9280ea143). Inspected the repository LICENSE, the TypeSafe component sources and `docs/content/docs/reference/components/typesafe_v1.mdx` at the pinned commit through the GitHub API, and read ByteChef's announcement post (2026-12-03); nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
