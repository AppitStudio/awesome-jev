# typed-decisions by Ken Graham (one System One-compatible API for hosted Jev, open decision models and LLMs, for side-by-side evaluation)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Python library and `td serve` server that put many decision backends behind the System One API (`POST /v1/systemone`): hosted Jev through `typesafe-sdk`, open decision models with their own System One servers (Kev, OpenJev and others), and adapters for models that lack one. Two clients, `JevClient` and `DecisionsClient` (OpenAI Decisions API), share the same `Noul`/`Choice`/`Score` question types, so the same questions can be asked of Jev and alternatives and compared.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/klgraham/typed-decisions) |
| Maintainer | [Ken Graham](https://github.com/klgraham). Independently curated. |
| Format | Python library + CLI server |
| Requirements | Python and uv; a `TYPESAFE_API_KEY` for hosted Jev (optional for local models); extra dependencies for local backends. |
| License | [MIT](https://github.com/klgraham/typed-decisions/blob/fcc39b534deb25fd182aa0d6fff76fdc6d981a4f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/typed_decisions/backends/systemone_http.py`](https://github.com/klgraham/typed-decisions/blob/fcc39b534deb25fd182aa0d6fff76fdc6d981a4f/src/typed_decisions/backends/systemone_http.py) at the pinned commit. |

## When to use

- Developers comparing Jev with open decision models or the OpenAI Decisions API on the same typed questions.
- Mismatch: production routing; the author says its only purpose is evaluation and the internals may change.

## How it works

Requests for `jev-latest`, `jev-preview` or `jev-1.13.0` are forwarded through `typesafe-sdk` to `https://api.typesafe.ai` by the System One HTTP backend; the key is read only from `TYPESAFE_API_KEY`, and other model names route to local or third-party backends. Integration evidence: [`src/typed_decisions/backends/systemone_http.py`](https://github.com/klgraham/typed-decisions/blob/fcc39b534deb25fd182aa0d6fff76fdc6d981a4f/src/typed_decisions/backends/systemone_http.py).

## Get started

Install from the repository with uv, then serve a model and call it with `JevClient` or any System One client.

```sh
git clone https://github.com/klgraham/typed-decisions && cd typed-decisions
uv sync
export TYPESAFE_API_KEY=...   # only needed for hosted Jev
uv run td serve --model kev-4b --launch --port 8080
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Design notes: [github.com/klgraham/typed-decisions/blob/main/docs/design.md](https://github.com/klgraham/typed-decisions/blob/main/docs/design.md)
- Example request: [github.com/klgraham/typed-decisions/blob/main/examples/support-ticket.json](https://github.com/klgraham/typed-decisions/blob/main/examples/support-ticket.json)

## Limits and data handling

Hosted Jev calls send your state and questions to TypeSafe; local models download weights to your machine. Version 0.2.0; everything except the two clients is internal and may change.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit fcc39b534deb](https://github.com/klgraham/typed-decisions/tree/fcc39b534deb25fd182aa0d6fff76fdc6d981a4f). Inspected the README, LICENSE, `docs/design.md` and the System One HTTP backend at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
