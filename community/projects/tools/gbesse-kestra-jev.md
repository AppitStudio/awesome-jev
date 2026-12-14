# Kestra Jev flow by gbesse (importable Kestra flow that asks Jev a yes/no question and outputs a route and probability)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A single importable Kestra flow: give it `content`, a `question` and a `threshold`, and a Python task asks Jev and outputs `route` and `probability` for the next tasks to branch on. A lighter alternative to the official Kestra TypeSafe plugin when you just want one decision step in a flow.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/kestra-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Kestra flow (YAML + Python task) |
| Requirements | Kestra with a Docker-capable worker; Kestra secret `JEV_API_KEY`. |
| License | [MIT](https://github.com/gbesse/kestra-jev/blob/357d42497775bcf815d0b93cfffd482df1e52dc5/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`flow.yaml`](https://github.com/gbesse/kestra-jev/blob/357d42497775bcf815d0b93cfffd482df1e52dc5/flow.yaml) at the pinned commit. |

## When to use

- Kestra users who want a quick Jev branch (route or hold) inside an existing flow.
- Mismatch: typed multi-option questions or production plugin features; use the official Kestra TypeSafe plugin for those.

## How it works

`flow.yaml` runs a Python task in `ghcr.io/kestra-io/kestrapy` that posts the content and question to TypeSafe's System One API (`jev-1.13.0`) and compares the answer's probability with your threshold. Integration evidence: [`flow.yaml`](https://github.com/gbesse/kestra-jev/blob/357d42497775bcf815d0b93cfffd482df1e52dc5/flow.yaml).

## Get started

Import the flow, add the secret and run it with the three inputs.

```sh
# in Kestra: Flows → Import → flow.yaml
# add secret JEV_API_KEY, then run with inputs content, question, threshold
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Flow: [github.com/gbesse/kestra-jev/blob/357d42497775bcf815d0b93cfffd482df1e52dc5/flow.yaml](https://github.com/gbesse/kestra-jev/blob/357d42497775bcf815d0b93cfffd482df1e52dc5/flow.yaml)

## Limits and data handling

Flow content goes to TypeSafe. Community example with integration tests; not an official Kestra plugin.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 357d42497775](https://github.com/gbesse/kestra-jev/tree/357d42497775bcf815d0b93cfffd482df1e52dc5). Inspected the README, LICENSE status and `flow.yaml` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
