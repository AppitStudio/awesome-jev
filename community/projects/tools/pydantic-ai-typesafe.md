# Pydantic AI TypeSafeModel and Pydantic AI Gateway (run Pydantic AI agents on Jev, optionally through Pydantic's gateway)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Pydantic AI has a built-in `TypeSafeModel` (`typesafe:jev-latest`): give an agent an output type and Jev answers every field in one request, each with its own confidence, and can also pick tools and hand-offs. It is a `DecisionModel`, so the docs cover thresholds and escalating to a language model where Jev cannot answer. Pydantic AI Gateway can also proxy Jev natively (bring your own TypeSafe key), adding metering, spend limits and input guardrails next to your other models.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pydantic/pydantic-ai) |
| Maintainer | [Pydantic (pydantic)](https://github.com/pydantic). Independently curated. |
| Format | Python library (`pydantic-ai-slim[typesafe]`) + hosted gateway |
| Requirements | Python; `pydantic-ai-slim[typesafe]`; a TypeSafe API key, or a Pydantic AI Gateway key with a TypeSafe provider configured in Logfire. |
| License | [MIT](https://github.com/pydantic/pydantic-ai/blob/170682c5e9efbdf6a46f07b117cefd8dd04463ca/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pydantic_ai_slim/pydantic_ai/models/typesafe.py`](https://github.com/pydantic/pydantic-ai/blob/170682c5e9efbdf6a46f07b117cefd8dd04463ca/pydantic_ai_slim/pydantic_ai/models/typesafe.py) at the pinned commit. |

## When to use

- Pydantic AI users who want typed classification, guards or judging with per-field confidence.
- Mismatch: generating text; Jev only answers typed questions, so escalate to a language model for that.

## How it works

`pydantic_ai_slim/pydantic_ai/models/typesafe.py` maps output types, tools and message history to System One questions; `providers/typesafe.py` points at `api.typesafe.ai` or a gateway `base_url` such as `https://gateway-us.pydantic.dev/proxy/typesafe`. Integration evidence: [`pydantic_ai_slim/pydantic_ai/models/typesafe.py`](https://github.com/pydantic/pydantic-ai/blob/170682c5e9efbdf6a46f07b117cefd8dd04463ca/pydantic_ai_slim/pydantic_ai/models/typesafe.py).

## Get started

Install the extra, set your key and run an agent on Jev.

```sh
uv add "pydantic-ai-slim[typesafe]"
export TYPESAFE_API_KEY=...
# from pydantic_ai import Agent
# agent = Agent('typesafe:jev-latest', output_type=bool, instructions='Is this request harmful?')
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- TypeSafe model docs: [pydantic.dev/docs/ai/models/typesafe/](https://pydantic.dev/docs/ai/models/typesafe/)
- Gateway announcement: [pydantic.dev/articles/jev-pydantic-ai-gateway](https://pydantic.dev/articles/jev-pydantic-ai-gateway)

## Limits and data handling

Agent input goes to TypeSafe, or through Pydantic's gateway when you use it (gateway streaming and the playground do not support Jev). `jev-latest` moves between releases, so pin a version once thresholds are tuned, as the docs advise.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 170682c5e9ef](https://github.com/pydantic/pydantic-ai/tree/170682c5e9efbdf6a46f07b117cefd8dd04463ca). Inspected `docs/models/typesafe.md`, `pydantic_ai_slim/pydantic_ai/models/typesafe.py` and the MIT LICENSE in a sparse checkout at the pinned commit, and read Pydantic's gateway announcement (2026-09-25); nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
