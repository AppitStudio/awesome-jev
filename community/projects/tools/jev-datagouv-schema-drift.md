# Jev data.gouv.fr Schema Drift by gbesse (classifies schema and resource changes between versions of a data.gouv.fr dataset)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

French-language Node.js library and CLI that turns a sourced comparison of two versions of a data.gouv.fr dataset into an explicit, reviewable category such as unchanged or probable breaking change. Checkable rules run in code first (some cases need zero Jev calls), and uncertain answers are marked for human review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-datagouv-schema-drift) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Node.js library and CLI |
| Requirements | Node.js 22+; `TYPESAFE_API_KEY` for live checks. |
| License | [MIT](https://github.com/gbesse/jev-datagouv-schema-drift/blob/8e82eb2521d1bee841e369c8accf831d075ff82d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/gbesse/jev-datagouv-schema-drift/blob/8e82eb2521d1bee841e369c8accf831d075ff82d/src/jev.mjs) at the pinned commit. |

## When to use

- Data consumers of French open data who want early warning when a dataset's schema shifts.
- Mismatch: fetching datasets automatically; you supply the sourced comparison.

## How it works

`src/jev.mjs` posts the schema and resource comparison to TypeSafe's System One API (`jev-1.13.0`); `src/index.mjs` applies the deterministic rules and the review threshold. Integration evidence: [`src/jev.mjs`](https://github.com/gbesse/jev-datagouv-schema-drift/blob/8e82eb2521d1bee841e369c8accf831d075ff82d/src/jev.mjs).

## Get started

Run the three offline demos, then compare real dataset versions.

```sh
git clone https://github.com/gbesse/jev-datagouv-schema-drift.git
cd jev-datagouv-schema-drift && npm install
npm run demo   # synthetic data, no network
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo: [github.com/gbesse/jev-datagouv-schema-drift/blob/8e82eb2521d1bee841e369c8accf831d075ff82d/examples/demo.mjs](https://github.com/gbesse/jev-datagouv-schema-drift/blob/8e82eb2521d1bee841e369c8accf831d075ff82d/examples/demo.mjs)

## Limits and data handling

Schema and resource metadata go to TypeSafe. The demos use synthetic probabilities and do not measure Jev quality.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 8e82eb2521d1](https://github.com/gbesse/jev-datagouv-schema-drift/tree/8e82eb2521d1bee841e369c8accf831d075ff82d). Inspected the README, LICENSE status and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. README in French. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
