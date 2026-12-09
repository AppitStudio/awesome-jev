# HOA by Don Johnson (composable Rust crates for Jev's System One API and the A2A 1.0 protocol: types, validators, codecs, transport and limits)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A set of Rust crates that give programs typed, validated access to Jev's Choice, Score, Noul and experimental Box judgments, and separately to A2A 1.0 (agent cards, messages, tasks, streams), with an optional adapter that carries a Jev inference over A2A. Requests and responses are checked against a pinned Jev contract, probabilities are passed through without thresholds, every call reports whether it may already have run, and the retry classifier won't resend a call that might have executed. No unsafe code and no hidden default limits or timeouts. 0.1.0 on crates.io, pre-1.0. Same author as the listed Jevlin Zig SDK.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/copyleftdev/hoa-rs) |
| Maintainer | [Don Johnson (copyleftdev)](https://github.com/copyleftdev). Independently curated. |
| Format | Rust crates (crates.io `hoa` 0.1.0) |
| Requirements | Rust 1.99 (pinned in `rust-toolchain.toml`), plus `cmake` and a C compiler for AWS-LC when building TLS; a TypeSafe key for live Jev calls. |
| License | [MIT or Apache-2.0](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/LICENSE-APACHE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`crates/hoa-jev-client/src/lib.rs`](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/crates/hoa-jev-client/src/lib.rs) at the pinned commit. |

## When to use

- Rust services that need strict request/response validation, explicit limits and retry safety around Jev calls, or Jev results exposed over A2A.
- Mismatch: quick scripts; the official SDKs are simpler, and HOA deliberately has no routing or policy layer.

## How it works

`hoa-jev-client` sends System One requests to TypeSafe's direct route `https://api.typesafe.ai/v1/systemone` over the HOA transport; `hoa-jev-types` validates them against `specs/jev/contract.toml` (aliases `jev-latest` and `jev-preview`, versions `jev-1.14.0` and `jev-1.13.0`). The conformance notes record one live request answered by `jev-1.14.0` on 2026-12-09. Integration evidence: [`crates/hoa-jev-client/src/lib.rs`](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/crates/hoa-jev-client/src/lib.rs).

## Get started

Add the facade crate with the `jev` feature, or depend on the individual crates.

```sh
cargo add hoa --features jev
# or build and check from source
git clone https://github.com/copyleftdev/hoa-rs && cd hoa-rs
make check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Compatibility: [github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/compatibility.md](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/compatibility.md)
- Conformance: [github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/conformance.md](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/conformance.md)
- Known limitations: [github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/known-limitations.md](https://github.com/copyleftdev/hoa-rs/blob/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e/docs/known-limitations.md)
- Crate docs: [docs.rs/hoa](https://docs.rs/hoa)

## Limits and data handling

Pre-1.0; minor versions may break. HTTP/2, gRPC and A2A push notifications are not supported yet (see the known-limitations doc). The public repository is generated from a private development repository, so pull requests are ported by hand. Live calls send your state to TypeSafe.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 7f52ae0cfe7a](https://github.com/copyleftdev/hoa-rs/tree/7f52ae0cfe7ad5e7d1d247ba90832eb03624136e). Inspected the README, LICENSE-MIT, LICENSE-APACHE, the pinned contract and `crates/hoa-jev-client/src/lib.rs` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
