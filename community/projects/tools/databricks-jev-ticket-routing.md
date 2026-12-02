# Customer Ticket Routing with Jev and Delta Lake by Joshua Schuessler (Bronze → Silver → Gold Databricks pipeline)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Azure Databricks notebooks that route customer support tickets through a medallion pipeline: raw messages land in Bronze, one Jev call per ticket writes the department, an urgency score (0–4) and the probability a specialist is needed to Silver, and application rules turn those into AUTO_ROUTE, ESCALATE, HUMAN_REVIEW or RETRY actions in Gold. It compares the results with keyword rules on ambiguous tickets. Based on a DataCamp tutorial and the TypeSafe quickstart; the author's additions are the pipeline structure, failure handling, the rule comparison and incremental appends. Thresholds are illustrative, not calibrated.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/joshua-schuessler/Databricks-Jev-Showcase) |
| Maintainer | [Joshua Schuessler (joshua-schuessler)](https://github.com/joshua-schuessler). Independently curated. |
| Format | Databricks notebooks (Python) |
| Requirements | An Azure Databricks workspace; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`self-guided.ipynb`](https://github.com/joshua-schuessler/Databricks-Jev-Showcase/blob/eafd5edef5747072a51a5b5a2e2dfe2fe29c6d78/self-guided.ipynb) at the pinned commit. |

## When to use

- Data engineers who want a worked example of Jev inside a lakehouse pipeline.
- Mismatch: a production router; the sample has 15 tickets and uncalibrated thresholds.

## How it works

`self-guided.ipynb` posts each ticket to `https://api.typesafe.ai/v1/systemone` with category, urgency and review questions and writes the answers to Delta tables. Integration evidence: [`self-guided.ipynb`](https://github.com/joshua-schuessler/Databricks-Jev-Showcase/blob/eafd5edef5747072a51a5b5a2e2dfe2fe29c6d78/self-guided.ipynb).

## Get started

Import the notebooks into Databricks, add your key as a secret and run them in order.

```sh
git clone https://github.com/joshua-schuessler/Databricks-Jev-Showcase
# import self-guided.ipynb into Azure Databricks
# set TYPESAFE_API_KEY (e.g. a Databricks secret) and run all cells
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results and attribution: [github.com/joshua-schuessler/Databricks-Jev-Showcase#readme](https://github.com/joshua-schuessler/Databricks-Jev-Showcase#readme)

## Limits and data handling

Ticket text goes to TypeSafe. Derived from a DataCamp tutorial; see the README's attribution section. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit eafd5edef574](https://github.com/joshua-schuessler/Databricks-Jev-Showcase/tree/eafd5edef5747072a51a5b5a2e2dfe2fe29c6d78). Inspected the README, licence status (no licence file) and `self-guided.ipynb` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
