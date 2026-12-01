# TypeSafe SDK for Rust by Safvan Husain (async Rust client for the System One API, modelled on the official TypeScript SDK v0.7.0)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Async Rust client for TypeSafe's `/v1/systemone` API, ported from the official TypeScript SDK v0.7.0. Builders create Noul, Choice and Score questions, responses come back as an `Answer` enum per question, and the client reads `TYPESAFE_API_KEY`, defaults to `jev-latest` (override with `TYPESAFE_DEFAULT_MODEL`) and can list the models on your account. Unofficial and not on crates.io; one of several community Rust clients.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/safvan-husain/typesafe-sdk-rs) |
| Maintainer | Safvan Husain ([safvan-husain](https://github.com/safvan-husain)). Independently curated. |
| Format | Rust library crate (local path or git dependency) |
| Requirements | Rust with Tokio; a TypeSafe API key. |
| License | [MIT](https://github.com/safvan-husain/typesafe-sdk-rs/blob/134f619b9ca837db0cb2f772fa157afe8723e635/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.rs`](https://github.com/safvan-husain/typesafe-sdk-rs/blob/134f619b9ca837db0cb2f772fa157afe8723e635/src/client.rs) at the pinned commit. |

## When to use

- Rust services that want typed Jev calls without hand-writing the HTTP layer.
- Mismatch: an official SDK; this is a community port.

## How it works

`src/client.rs` sends requests to `https://api.typesafe.ai` with an SDK user agent and maps typed answers into the `Answer` enum. Integration evidence: [`src/client.rs`](https://github.com/safvan-husain/typesafe-sdk-rs/blob/134f619b9ca837db0cb2f772fa157afe8723e635/src/client.rs).

## Get started

Add the crate from a local checkout and call `system_one` from Tokio.

```sh
git clone https://github.com/safvan-husain/typesafe-sdk-rs
cargo add typesafe-sdk --path ../typesafe-sdk-rs
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Quickstart and question types (README): [github.com/safvan-husain/typesafe-sdk-rs#readme](https://github.com/safvan-husain/typesafe-sdk-rs#readme)

## Limits and data handling

Unofficial; tracks the TypeScript SDK v0.7.0 at the time of porting.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 134f619b9ca8](https://github.com/safvan-husain/typesafe-sdk-rs/tree/134f619b9ca837db0cb2f772fa157afe8723e635). Inspected the README, LICENSE and `src/client.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
