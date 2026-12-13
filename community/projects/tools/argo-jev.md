# argo-jev by gbesse (Argo Workflows template that returns a Jev route and probability for branching)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Kubernetes WorkflowTemplate, `jev-semantic-gate`, that asks Jev one question about a piece of content and returns `route` and `probability` output parameters, so later DAG steps can branch on yes, no or review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/argo-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Argo WorkflowTemplate (YAML with an inline Python step) |
| Requirements | Argo Workflows on Kubernetes and a Secret `jev-credentials` with key `api-key`. |
| License | [MIT](https://github.com/gbesse/argo-jev/blob/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`workflowtemplate.yaml`](https://github.com/gbesse/argo-jev/blob/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15/workflowtemplate.yaml) at the pinned commit. |

## When to use

- Argo DAGs that need a semantic gate (publish or hold, route A or B) between steps.
- Mismatch: high-volume per-item classification; each call is a pod step.

## How it works

`workflowtemplate.yaml` runs a `python:3.12-alpine` step that posts the content to TypeSafe's System One API (`jev-1.13.0`) and writes the route and probability as outputs. Integration evidence: [`workflowtemplate.yaml`](https://github.com/gbesse/argo-jev/blob/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15/workflowtemplate.yaml).

## Get started

Create the secret, apply the template, and call it from your workflow.

```sh
kubectl create secret generic jev-credentials --from-literal=api-key=...
kubectl apply -f workflowtemplate.yaml
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Template: [github.com/gbesse/argo-jev/blob/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15/workflowtemplate.yaml](https://github.com/gbesse/argo-jev/blob/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15/workflowtemplate.yaml)

## Limits and data handling

Content passed to the template goes to TypeSafe. The template is a building block, not a full workflow.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit cc9ce075fbb4](https://github.com/gbesse/argo-jev/tree/cc9ce075fbb4a91a52eb87b2eff8022c24df9e15). Inspected the README, LICENSE and `workflowtemplate.yaml` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
