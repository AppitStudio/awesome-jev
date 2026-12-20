# intelligent-model-router

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Rust model-recommendation service that combines hard rules, TypeSafe Jev semantic judgments and weighted fusion to return top-K models with reasons.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/eric950907/intelligent-model-router) |
| Maintainer | [eric950907](https://github.com/eric950907). Independently curated. |
| Format | Rust HTTP service and CLI (MIT; README in Chinese/English) |
| Requirements | Rust 1.85+, a LiteLLM-style `model_list` file, and `TYPESAFE_API_KEY` (service degrades without it). |
| License | [MIT](https://github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`crates/core/src/judgment.rs`](https://github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/crates/core/src/judgment.rs) at the pinned commit. |

## When to use

- You run an LLM gateway (LiteLLM-style `model_list`) and want a recommender that explains which model suits a request.
- You want a Jev-backed router that degrades to deterministic ranking when the backend is unavailable.

## How it works

Filters candidates by code rules, asks Jev via `api.typesafe.ai` (`crates/core/src/judgment.rs`), fuses scores, and renders template reasons; without a key or network it returns a deterministic `degraded: true` ranking. Integration evidence: [`crates/core/src/judgment.rs`](https://github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/crates/core/src/judgment.rs).

## Get started

Build with Cargo, copy `.env.example`, set `TYPESAFE_API_KEY`, and start the HTTP service.

```sh
git clone https://github.com/eric950907/intelligent-model-router.git
cd intelligent-model-router
cargo build --release
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/crates/core/src/judgment.rs](https://github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/crates/core/src/judgment.rs)
- Project README: [github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/README.md](https://github.com/eric950907/intelligent-model-router/blob/7e7592bc691d3ee034c9066707f9af096feafaeb/README.md)

## Limits and data handling

Sends a truncated request excerpt and candidate metadata to api.typesafe.ai (README notes 451 errors may need a proxy). Main README is Chinese; English and Traditional Chinese versions exist. Recommends only; it does not forward calls.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 7e7592bc691d](https://github.com/eric950907/intelligent-model-router/tree/7e7592bc691d3ee034c9066707f9af096feafaeb). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
