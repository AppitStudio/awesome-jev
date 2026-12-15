# MotherDuck prompt_jev

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

SQL function in MotherDuck that sends each row's text or images, with a question, to Jev and returns a typed decision with calibrated probabilities, so you can classify, score or locate things across a whole table in one query.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://motherduck.com/docs/sql-reference/motherduck-sql-reference/ai-functions/prompt-jev/) |
| Maintainer | [MotherDuck](https://motherduck.com). Independently curated. |
| Format | Built-in SQL function `prompt_jev()` in MotherDuck (cloud DuckDB). |
| Requirements | A MotherDuck account with AI functions enabled (an org admin can turn `prompt_jev` off). No TypeSafe account is needed: MotherDuck calls Jev and bills usage itself. |
| License | Closed source, part of the hosted MotherDuck service. No public repository. |
| Pricing and access | Commercial product. Usage is billed in AI Units ($1.00 each; only input tokens are charged for `prompt_jev`). Lite and Business plans have a default soft limit of 10 AI Units a day for advanced AI functions; Lite starts at $0 and Business is $250 per org per month plus usage, with a 7-day trial. See [MotherDuck pricing](https://motherduck.com/product/pricing/). Checked 2026-12-16. |
| Jev evidence | [prompt_jev reference](https://motherduck.com/docs/sql-reference/motherduck-sql-reference/ai-functions/prompt-jev/) and the [self-healing pipelines recipe](https://motherduck.com/docs/cookbook/self-healing-flights/), which uses it in code. Vendor documentation; the implementation could not be inspected. |
| Disclosure | Closed source and commercial. AI-assisted catalog review; no affiliation with MotherDuck. Listing is not an endorsement. No live query was run. |

## When to use

- Classify, route or score rows of text already in MotherDuck (support messages, logs, reviews) with a Noul, Choice, multiple-choice or Score question, without moving the data to another service.
- Locate objects in stored images with a `box` question.
- Keep the decision in SQL so later queries can filter on the answer and its confidence.

It fits teams whose data is already in MotherDuck. Outside MotherDuck, look at [pg_prompt_jev](pg-prompt-jev.md) for PostgreSQL, or the official SDKs.

## How it works

- `prompt_jev(input, instructions, choice := [...])` and similar forms (`noul`, `multiple_choice`, `score`, `box`, or several `questions`) return a typed result with probabilities or confidence. It never returns free text.
- Rows are batched, 32 per request by default (`batch_size` changes this). Text runs against `jev-latest`, and images against `jev-1.14.0`. There is no model parameter.
- A row that fails returns `NULL` without failing the query; a TypeSafe validation error fails the query.

## Get started

```sql
SELECT prompt_jev(
  message,
  'Which team should handle this?',
  choice := ['billing', 'technical', 'sales']
)
FROM support_messages;
```

Each query sends live requests to TypeSafe through MotherDuck and uses AI Units. This query was not run on the review host.

## Examples and demos

- [prompt_jev reference](https://motherduck.com/docs/sql-reference/motherduck-sql-reference/ai-functions/prompt-jev/): syntax, cost estimates per row, and worked examples.
- [Self-healing pipelines recipe](https://motherduck.com/docs/cookbook/self-healing-flights/): uses `prompt_jev` to group pipeline failures into incidents.

## Limits and data handling

- Text, images, instructions and criteria are sent to TypeSafe's servers in the United States, from every MotherDuck region. Using it on PHI requires a HIPAA BAA with MotherDuck.
- On Lite, AI functions may be limited; the docs list "organization is on Lite (with limits)" as one cause of the "not available" error.
- A valid response can still be a wrong decision; MotherDuck links to TypeSafe's model limitations.
- Source code is not public, so this listing relies on vendor documentation.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia): MotherDuck's `prompt_jev` reference page, the pricing page and the self-healing recipe source. AI-assisted documentation review. **No live MotherDuck query or Jev call.** Catalog checks (`npm run check`) only verify Awesome Jev navigation.
