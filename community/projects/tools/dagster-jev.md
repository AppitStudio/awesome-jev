# dagster-jev by gbesse (blocking Dagster asset check that asks Jev a yes/no question about each materialization)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Dagster asset check driven by one Jev question, such as "Is the review safe to publish?". The asset emits `content` metadata when it materializes; the check passes on a confident yes, fails on a no, and fails for review when the answer is uncertain.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/dagster-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python module (Dagster asset check) |
| Requirements | `dagster>=1.11,<2` and a TypeSafe API key. |
| License | [MIT](https://github.com/gbesse/dagster-jev/blob/14435657f4e85ced3926c0c8bda48eba65ab73ea/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_common.py`](https://github.com/gbesse/dagster-jev/blob/14435657f4e85ced3926c0c8bda48eba65ab73ea/jev_common.py) at the pinned commit. |

## When to use

- Pipelines that should stop when generated or ingested text fails a plain-language check.
- Mismatch: large batches per asset; it asks about one `content` value per materialization.

## How it works

`jev_common.py` posts the content to `https://api.typesafe.ai/v1/systemone` (`jev-1.13.0`, threshold 0.8 by default) and maps the probability to yes, no or review; `dagster_jev.py` wraps it as `semantic_asset_check`. Integration evidence: [`jev_common.py`](https://github.com/gbesse/dagster-jev/blob/14435657f4e85ced3926c0c8bda48eba65ab73ea/jev_common.py).

## Get started

Add materialization metadata and register the check in your Definitions.

```sh
from dagster_jev import semantic_asset_check
asset_checks=[semantic_asset_check(my_asset, question="Is the review safe to publish?")]
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Route matrix example: [github.com/gbesse/dagster-jev/blob/14435657f4e85ced3926c0c8bda48eba65ab73ea/examples/route_matrix.py](https://github.com/gbesse/dagster-jev/blob/14435657f4e85ced3926c0c8bda48eba65ab73ea/examples/route_matrix.py)

## Limits and data handling

The asset's `content` text (up to 32 KB) goes to TypeSafe on every run. Uncertain answers fail the check by design.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 14435657f4e8](https://github.com/gbesse/dagster-jev/tree/14435657f4e85ced3926c0c8bda48eba65ab73ea). Inspected the README, LICENSE and `jev_common.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
