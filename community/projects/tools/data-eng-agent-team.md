# data-eng-agent-team by Michael Santos (data-engineering agent team where a model from a different provider reviews every output; Jev as an optional second gate)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

LangGraph agent team for data engineering (ETL, SQL/dbt, data quality, orchestration, cloud infra, docs): a lead splits the request, specialists write, deterministic checks run, and a reviewer from a different provider family must approve before human sign-off; the app refuses to start if author and reviewer share a provider. Jev is an optional second quality gate, enabled when a TypeSafe key is set. CLI and web UI; README in Portuguese and English.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/michael-eng-ai/data-eng-agent-team) |
| Maintainer | [Michael Santos](https://github.com/michael-eng-ai). Independently curated. |
| Format | Python (LangGraph + LiteLLM) CLI and web app |
| Requirements | Python with uv, keys for the LLM providers you choose, and optionally a TypeSafe key. |
| License | [MIT](https://github.com/michael-eng-ai/data-eng-agent-team/blob/39d17fbadaf75ea8d27ef6d0148e118d96185b8c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/de_team/jev.py`](https://github.com/michael-eng-ai/data-eng-agent-team/blob/39d17fbadaf75ea8d27ef6d0148e118d96185b8c/src/de_team/jev.py) at the pinned commit. |

## When to use

- Data teams experimenting with cross-provider review of agent output.
- Mismatch: Jev-first designs; Jev is optional here.

## How it works

`src/de_team/jev.py` posts the work and review to `https://api.typesafe.ai/v1/systemone` as a quality gate when `TYPESAFE_API_KEY` is set. Integration evidence: [`src/de_team/jev.py`](https://github.com/michael-eng-ai/data-eng-agent-team/blob/39d17fbadaf75ea8d27ef6d0148e118d96185b8c/src/de_team/jev.py).

## Get started

Install with uv, check the config and run a request.

```sh
git clone https://github.com/michael-eng-ai/data-eng-agent-team && cd data-eng-agent-team
uv sync
uv run de-team check-config
uv run de-team run "build a dbt model with revenue per customer from raw.orders"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English README: [github.com/michael-eng-ai/data-eng-agent-team/blob/main/README.en.md](https://github.com/michael-eng-ai/data-eng-agent-team/blob/main/README.en.md)

## Limits and data handling

Work is sent to the configured LLM providers and, if enabled, TypeSafe.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 39d17fbadaf7](https://github.com/michael-eng-ai/data-eng-agent-team/tree/39d17fbadaf75ea8d27ef6d0148e118d96185b8c). Inspected the README, LICENSE and `src/de_team/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
