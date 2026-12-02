# CleanFrame by Praveen Kumar (reproducible data cleaning where Jev answers the judgment calls once and the recipe replays with no AI)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Python data-cleaning engine that profiles a messy CSV or workbook, proposes a cleanup plan and saves it as a YAML recipe that replays on next month's file with pure pandas and zero AI calls, stopping when the schema drifts. For the calls rules can't make (is `BLR` another name for `Bangalore`, does `none` mean missing, which source column maps to a schema field) it can ask a decision model such as Jev typed questions while planning. Answers that change data are applied only above a 0.9 probability, everything else is recorded as a suggestion, and every answer is frozen into the recipe for review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/inboxpraveen/Cleanframe) |
| Maintainer | [Praveen Kumar (inboxpraveen)](https://github.com/inboxpraveen). Independently curated. |
| Format | Python package + CLI (`pip install cleanframe-engine`) |
| Requirements | Python 3.10+ and pandas; for typed decisions, a TypeSafe or OpenRouter key (or a self-hosted System One server). Rules-only mode needs no key. |
| License | [Apache-2.0](https://github.com/inboxpraveen/Cleanframe/blob/a6604b0baaf375516bb84abba0076390f634f1f9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`cleanframe/decisions.py`](https://github.com/inboxpraveen/Cleanframe/blob/a6604b0baaf375516bb84abba0076390f634f1f9/cleanframe/decisions.py) at the pinned commit. |

## When to use

- Teams that receive the same messy spreadsheet every month and want a reviewable, deterministic recipe instead of re-cleaning by hand.
- Mismatch: one-off exploration of a dataframe; a chat-with-your-data tool is quicker for that.

## How it works

`cleanframe/decisions.py` implements the System One wire contract (`POST /v1/systemone` with `model`, `state` and named questions) with the standard library and accepts `typesafe/jev-latest`, `openrouter/typesafe/jev-1.14` or a self-hosted `systemone/<model>`; accepted answers become ordinary recipe ops and are logged in `recipe.meta["decisions"]`. Integration evidence: [`cleanframe/decisions.py`](https://github.com/inboxpraveen/Cleanframe/blob/a6604b0baaf375516bb84abba0076390f634f1f9/cleanframe/decisions.py).

## Get started

Run the bundled demo (no key needed), then clean your own file with Jev answering the judgment calls.

```sh
pip install cleanframe-engine
cleanframe demo
export TYPESAFE_API_KEY=...
# in Python: cf.clean(df, target_schema="customer.schema.yaml", decision_model="typesafe/jev-latest")
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Browser demo and docs: [github.com/inboxpraveen/Cleanframe#readme](https://github.com/inboxpraveen/Cleanframe#readme)
- Wiki: [github.com/inboxpraveen/Cleanframe/wiki](https://github.com/inboxpraveen/Cleanframe/wiki)

## Limits and data handling

With typed decisions on, column names, value patterns and (under `llm_exposure="sample"`) a column's distinct values go to TypeSafe or OpenRouter. Dates and numbers stay with CleanFrame's own parsers.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit a6604b0baaf3](https://github.com/inboxpraveen/Cleanframe/tree/a6604b0baaf375516bb84abba0076390f634f1f9). Inspected the README, LICENSE and `cleanframe/decisions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
