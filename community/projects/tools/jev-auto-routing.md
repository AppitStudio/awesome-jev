# Jev Auto by Ahmet Can (a local `auto` model for Hermes and OpenCode where Jev picks the provider and model for each request)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A loopback OpenAI-compatible service that exposes one model, `auto`, to Hermes and OpenCode. For each request Jev (through OpenRouter's Decisions API) classifies the workload and difficulty and picks a route from `routes.json`: a flat-rate subscription you already pay for, a cheaper OpenRouter model, or premium Claude only when you enable it. A dashboard shows routes, spend and a ledger.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Ecancan/jev-auto-routing) |
| Maintainer | [Ahmet Can (Ecancan)](https://github.com/Ecancan). Independently curated. |
| Format | Python service + CLI + web dashboard |
| Requirements | Python 3.9+; Hermes and/or OpenCode; an OpenRouter key (Jev decisions and budget routes); the subscription route reuses Hermes's own openai-codex sign-in. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_router/router.py`](https://github.com/Ecancan/jev-auto-routing/blob/d19ed98766d3bc9578c1bf3a5639ddfd5769058d/src/jev_router/router.py) at the pinned commit. |

## When to use

- Hermes or OpenCode users with several subscriptions and an OpenRouter budget who want each request sent to the cheapest route likely to work.
- Mismatch: shared or remote hosting; it is built as a single-user loopback service.

## How it works

`src/jev_router/router.py` sends Choice questions to `https://openrouter.ai/api/alpha/decisions` with `typesafe/jev-1.13` (set in `data/routes.example.json`) and falls back to the router's top route when Jev is unavailable or not confident; `pool.py` builds the shortlist. Integration evidence: [`src/jev_router/router.py`](https://github.com/Ecancan/jev-auto-routing/blob/d19ed98766d3bc9578c1bf3a5639ddfd5769058d/src/jev_router/router.py).

## Get started

Install into a virtualenv, register it with Hermes or OpenCode, then start the loopback server.

```sh
git clone https://github.com/Ecancan/jev-auto-routing && cd jev-auto-routing
python3 -m venv .venv && . .venv/bin/activate
python -m pip install -e .
jev-router install --hermes --opencode
jev-router            # serves on 127.0.0.1:8766
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture and request flow: [github.com/Ecancan/jev-auto-routing/blob/d19ed98766d3bc9578c1bf3a5639ddfd5769058d/docs/architecture.md](https://github.com/Ecancan/jev-auto-routing/blob/d19ed98766d3bc9578c1bf3a5639ddfd5769058d/docs/architecture.md)

## Limits and data handling

Prompts are summarised to OpenRouter for the Jev decision and then go to the chosen provider. The subscription route depends on Hermes's openai-codex sign-in and that provider's terms. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit d19ed98766d3](https://github.com/Ecancan/jev-auto-routing/tree/d19ed98766d3bc9578c1bf3a5639ddfd5769058d). Inspected the README, licence status (no licence file) and `src/jev_router/router.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
