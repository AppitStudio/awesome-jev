# 1triage by ashwnn (first-pass SIEM alert triage with System One decision models, benchmarked on TypeSafe Jev 1.14 via OpenRouter)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An early open-source Rust service that ingests alerts from Wazuh, Microsoft Sentinel, Elastic, Splunk, OpenSearch, Graylog or generic JSON, normalises and enriches them, asks a decision model typed noul, choice and score questions (verdict, severity, tactic, needs-human), then applies deterministic policy and sends signed webhooks or a verdict back to the SIEM. It runs shadow-first, treats alert text as untrusted and escalates when the decision path is uncertain. The core is model-agnostic; the committed 2026-12-09 baseline ran `typesafe/jev-1.14` on OpenRouter across 28 fixtures.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ashwnn/1triage) |
| Maintainer | [ashwnn](https://github.com/ashwnn). Independently curated. |
| Format | Rust workspace (ingestion API, CLI, provider adapters, SIEM plugins) |
| Requirements | Stable Rust, and an OpenRouter key with a decision model such as `typesafe/jev-1.14` (Foundry, Azure OpenAI, local and mock adapters also exist). |
| License | [Apache-2.0](https://github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`crates/providers/src/openrouter.rs`](https://github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/crates/providers/src/openrouter.rs) at the pinned commit. |

## When to use

- Security teams experimenting with a decision model as a cautious first-pass filter in front of SIEM alerts, starting in shadow mode.
- Mismatch: a certified production SIEM integration today; marketplace publication and live SIEM certification are still open, and the quickstart calls the repo scaffolded in places.

## How it works

`crates/providers/src/openrouter.rs` posts the typed questions to OpenRouter's `/api/alpha/decisions` with a configured decision model such as `typesafe/jev-1.14`; `docs/benchmarks.md` and `eval/baselines/openrouter-2026-12-09.json` hold the Jev results. Integration evidence: [`crates/providers/src/openrouter.rs`](https://github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/crates/providers/src/openrouter.rs).

## Get started

Follow the local quickstart (mock decision endpoint, no credentials), then point the OpenRouter adapter at a Jev model in the config.

```sh
git clone https://github.com/ashwnn/1triage
cd 1triage
cargo test --workspace
# then set adapters.openrouter-main.model: typesafe/jev-1.14 (docs/configuration.md)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/docs/benchmarks.md](https://github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/docs/benchmarks.md)
- Configuration: [github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/docs/configuration.md](https://github.com/ashwnn/1triage/blob/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce/docs/configuration.md)

## Limits and data handling

Alert text and enrichment go to the configured provider; restricted sources can be routed to a local adapter. In the baseline Jev scored 0.571 verdict accuracy and labelled none of the five `cannot_tell` fixtures exactly (the author's numbers, not reproduced).

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 3a6a1ef62fd8](https://github.com/ashwnn/1triage/tree/3a6a1ef62fd81bbd9b570e45b0cd24671f2357ce). Inspected the README, the Apache-2.0 LICENSE, `crates/providers/src/openrouter.rs`, `docs/configuration.md` and `docs/benchmarks.md` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
