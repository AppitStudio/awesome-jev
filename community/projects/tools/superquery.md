# SuperQuery

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Python library that turns natural-language questions into validated, read-only SQL using decision models, with TypeSafe Jev through OpenRouter as the default.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bileet/superquery) |
| Maintainer | [bileet](https://github.com/bileet). Independently curated. |
| Format | Python library |
| Requirements | Python 3.12+; an OpenRouter API key for the default provider; optional SQLAlchemy extra and database driver for databases other than SQLite. |
| License | [MIT](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/superquery/providers/pydantic_ai.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/providers/pydantic_ai.py), [src/superquery/core/superquery.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/superquery.py), [src/superquery/core/validator.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/validator.py) at the pinned commit. |

## When to use

- You want users to ask questions of a known database schema without letting a model write arbitrary SQL.
- You want to inspect and validate the generated query before relying on its results.

## How it works

You declare tables as Pydantic models. Jev chooses the table, filter fields, constraints and query clauses in a series of parallel judgments. The library validates the plan and compiles parameterized read-only SQL. Ambiguous or low-confidence decisions are surfaced as clarification prompts, and an optional fallback LLM can extract other values or recover from errors. Integration evidence: [src/superquery/providers/pydantic_ai.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/providers/pydantic_ai.py), [src/superquery/core/superquery.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/superquery.py), [src/superquery/core/validator.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/validator.py) at the pinned commit.

## Get started

Install with `pip install git+https://github.com/bileet/superquery.git`. Set up OpenRouter credentials in your environment, then follow the SQLite quickstart in the upstream README to declare a model and await SuperQuery.query(...). The result exposes the generated SQL, its parameters and the rows. Each query is a live provider call and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/README.md)
- examples/sqlite/run.py: [examples/sqlite/run.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/examples/sqlite/run.py)
- Jev integration: [src/superquery/providers/pydantic_ai.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/providers/pydantic_ai.py)
- Jev integration: [src/superquery/core/superquery.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/superquery.py)
- Jev integration: [src/superquery/core/validator.py](https://github.com/bileet/superquery/blob/d8ec1da166adc5429513e62bb2cbc70fdbbe6750/src/superquery/core/validator.py)

## Limits and data handling

The default provider is fixed in the README to typesafe/jev-1.14 on OpenRouter; TypeSafe lists Jev 1.14 for upcoming deprecation, so check which model you configure. The question, schema details and candidate values are sent to the configured decision provider, and to the fallback provider if one is enabled. Use a database account with read-only permissions for additional protection.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit d8ec1da166ad](https://github.com/bileet/superquery/tree/d8ec1da166adc5429513e62bb2cbc70fdbbe6750). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
