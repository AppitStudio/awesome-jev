# Jev Routing by createrW (local enterprise LLM gateway MVP: restricted keys, per-person daily budgets with approvals, a reserve-then-settle ledger, and Jev intent classification to pick a model tier)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Chinese-language Go gateway you run with Docker Compose. It hands out restricted keys, caps spend at $25 per person per day with one- and two-level approvals for raises, reserves the worst case before each call and settles from provider usage in an append-only ledger, and explains every routing decision in plain words. With `model: auto`, Jev classifies the request's intent to choose a tier, then code picks the model and fallback chain within the key's scope and remaining budget; on a Jev timeout or error it falls back to static rules. Bifrost is embedded as the provider layer.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/createrW/jev-routing) |
| Maintainer | [createrW](https://github.com/createrW). Independently curated. |
| Format | Go service with a web console (Docker Compose) |
| Requirements | Docker with Compose v2; a TypeSafe API key and real provider keys only for non-mock use. |
| License | [MIT](https://github.com/createrW/jev-routing/blob/14590cb7b001c355e5206259ed302df9942c7955/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/jev/http.go`](https://github.com/createrW/jev-routing/blob/14590cb7b001c355e5206259ed302df9942c7955/internal/jev/http.go) at the pinned commit. |

## When to use

- Teams prototyping governed LLM access with budgets, approvals and explainable routing.
- Mismatch: production use; the README calls it a local MVP and says real Jev and real providers were not verified with real credentials.

## How it works

`internal/jev/http.go` implements `POST {base}/v1/systemone` against TypeSafe and requires a pinned model id such as `jev-1.14.0`; the default config uses a mock Jev and mock provider. Integration evidence: [`internal/jev/http.go`](https://github.com/createrW/jev-routing/blob/14590cb7b001c355e5206259ed302df9942c7955/internal/jev/http.go).

## Get started

Build and start the stack, run the end-to-end check, then log in to the console.

```sh
git clone https://github.com/createrW/jev-routing.git && cd jev-routing
docker compose up -d --build
docker compose exec jevgw jev-e2e
docker compose exec jevgw jev-token alice
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Console screenshots and known limits (README, Chinese): [github.com/createrW/jev-routing#readme](https://github.com/createrW/jev-routing#readme)

## Limits and data handling

With real Jev configured, request text goes to TypeSafe for intent classification; prompts and outputs are not stored in the database. Default results come from mocks and show engineering behaviour only.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 14590cb7b001](https://github.com/createrW/jev-routing/tree/14590cb7b001c355e5206259ed302df9942c7955). Inspected the README, LICENSE and `internal/jev/http.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
