# AIOps Platform by Sankalp (incident root-cause engine on a system dependency graph, with Jev as the fast ranking layer)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

AIOps demo with a root-cause analysis engine for microservices: it builds a system dependency graph from OpenTelemetry traces, metrics, logs and events, ranks suspects with a random-walk method (MicroRCA) and can hand a compact system state to Jev, which picks the most likely originating service. The README explains why: the full context for one incident was over 690,000 tokens, too slow and expensive for an LLM, while Jev answers from a condensed state in one call. A demo video walks through a fault-injection run.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sankalp-7/AIOps-platform) |
| Maintainer | [Sankalp (sankalp-7)](https://github.com/sankalp-7). Independently curated. |
| Format | Python RCA engine + demo |
| Requirements | Python; an OpenTelemetry-instrumented demo environment; a TypeSafe API key for the Jev ranker (`LLM_RANKER=jev`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`RCAEngine/rca_engine_with_rwr_otel.py`](https://github.com/sankalp-7/AIOps-platform/blob/327a46fc1f9fc345f125a7a76d813980869ae6ad/RCAEngine/rca_engine_with_rwr_otel.py) at the pinned commit. |

## When to use

- SRE and platform engineers exploring cheap model-based root-cause ranking.
- Mismatch: a production AIOps product; this is a demo on a sample microservice shop.

## How it works

`RCAEngine/rca_engine_with_rwr_otel.py` (`run_jev`) uses `typesafe_sdk.TypeSafeClient.system_one` with a `Choice` over the candidate services built from the serialized system state. Integration evidence: [`RCAEngine/rca_engine_with_rwr_otel.py`](https://github.com/sankalp-7/AIOps-platform/blob/327a46fc1f9fc345f125a7a76d813980869ae6ad/RCAEngine/rca_engine_with_rwr_otel.py).

## Get started

Configure your key and select the Jev ranker when running the RCA engine.

```sh
git clone https://github.com/sankalp-7/AIOps-platform && cd AIOps-platform
export TYPESAFE_API_KEY=...
export LLM_RANKER=jev   # or microrca
python RCAEngine/rca_engine_with_rwr_otel.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo walkthrough: [github.com/sankalp-7/AIOps-platform#readme](https://github.com/sankalp-7/AIOps-platform#readme)

## Limits and data handling

The condensed system state (service names, metrics and trace summaries) goes to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 327a46fc1f9f](https://github.com/sankalp-7/AIOps-platform/tree/327a46fc1f9fc345f125a7a76d813980869ae6ad). Inspected the README, licence status (no licence file) and `RCAEngine/rca_engine_with_rwr_otel.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
