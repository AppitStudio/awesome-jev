# AutoRubric

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Python library for rubric-based LLM/VLM output evaluation that can use TypeSafe Jev (`jev-latest`) as a one-request-per-item decision-model judge.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/delip/autorubric) |
| Maintainer | [delip](https://github.com/delip). Independently curated. |
| Format | Python library for rubric-based evaluation (custom MIT-based license) |
| Requirements | Python and `TYPESAFE_API_KEY` (typesafe extra) for Jev judging. |
| License | [MIT + NO CLAUDE (LicenseRef-MITNC-1.0; not OSI open source)](https://github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/autorubric/decision.py`](https://github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/src/autorubric/decision.py) at the pinned commit. |

## When to use

- You grade LLM outputs against rubrics and want a cheap decision-model judge, optionally a first pass with an LLM fallback.
- You want to compare Jev with other decision-model judges on the same rubric.

## How it works

`DecisionModelConfig(model="jev-latest")` routes each rubric criterion to the TypeSafe decision provider (`src/autorubric/decision.py`, `decision_providers.py`); other providers use OpenAI, Gemini or OpenRouter keys. Integration evidence: [`src/autorubric/decision.py`](https://github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/src/autorubric/decision.py).

## Get started

Install with the typesafe extra and set `TYPESAFE_API_KEY`.

```sh
pip install 'autorubric[typesafe]'
export TYPESAFE_API_KEY=your_key_here
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/src/autorubric/decision.py](https://github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/src/autorubric/decision.py)
- Project README: [github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/README.md](https://github.com/delip/autorubric/blob/2da87c29c14337e33dbb48a98d1bc71af62e5a2f/README.md)

## Limits and data handling

The license is a custom MIT-based "no Claude" license, so it is not OSI open source; read it before use. Jev is one of several judge options. Judge calls are billed by each provider.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 2da87c29c143](https://github.com/delip/autorubric/tree/2da87c29c14337e33dbb48a98d1bc71af62e5a2f). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
