# Jev date extractor by Safvan Husain (Rust library that uses Jev to find date mentions in a conversation and resolve them against a reference date)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Small Rust library: give it a conversation and a reference date, and `extract_dates` asks Jev Choice questions to find which messages mention dates and how to resolve them, then computes concrete dates in code with the `time` crate. Live tests and run-comparison tools sit in a separate `tools/` crate. Builds on the same author's typesafe-sdk-rs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/safvan-husain/jev-date-extractor) |
| Maintainer | Safvan Husain ([safvan-husain](https://github.com/safvan-husain)). Independently curated. |
| Format | Rust library crate (git dependency) |
| Requirements | Rust (edition 2024) with Tokio; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib.rs`](https://github.com/safvan-husain/jev-date-extractor/blob/ace29790d6a1aab48f02dd25ce8be939be33e211/src/lib.rs) at the pinned commit. |

## When to use

- Rust developers who need relative dates ("next Friday") in chat resolved without generating text.
- Mismatch: general NER; it only handles dates.

## How it works

`src/lib.rs` builds Choice questions with the `typesafe-sdk` crate (model `jev-latest`) and turns the answers into resolved dates. Integration evidence: [`src/lib.rs`](https://github.com/safvan-husain/jev-date-extractor/blob/ace29790d6a1aab48f02dd25ce8be939be33e211/src/lib.rs).

## Get started

Add the crate as a git dependency and call `extract_dates` from a Tokio runtime.

```sh
cargo add jev-date-extractor --git https://github.com/safvan-husain/jev-date-extractor
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live test tools: [github.com/safvan-husain/jev-date-extractor/tree/main/tools](https://github.com/safvan-husain/jev-date-extractor/tree/main/tools)

## Limits and data handling

Conversation text goes to TypeSafe. Early project with a short README. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit ace29790d6a1](https://github.com/safvan-husain/jev-date-extractor/tree/ace29790d6a1aab48f02dd25ce8be939be33e211). Inspected the README, licence status (no licence file) and `src/lib.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
