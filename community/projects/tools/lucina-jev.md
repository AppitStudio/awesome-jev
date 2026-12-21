# lucina-jev

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Small Rust client for TypeSafe's `POST /v1/systemone` with typed choice, score and noul decisions, a quota breaker and usage logging.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gvitolocs/lucina-jev) |
| Maintainer | [gvitolocs](https://github.com/gvitolocs). Independently curated. |
| Format | Rust crate (MIT declared in Cargo.toml; no LICENSE file) |
| Requirements | Rust toolchain and a TypeSafe key for live calls. |
| License | MIT declared in Cargo.toml (no LICENSE file) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib.rs`](https://github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/src/lib.rs) at the pinned commit. |

## When to use

- You want a minimal typed Rust client for Jev decisions with a built-in quota circuit breaker.
- You want a small reference for the System One request shape in Rust.

## How it works

`src/lib.rs` defines the client against `https://api.typesafe.ai/v1/systemone`, typed decision kinds, a quota breaker and usage logging. Integration evidence: [`src/lib.rs`](https://github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/src/lib.rs).

## Get started

Clone the repository and run the crate's checks; live calls need a TypeSafe key.

```sh
git clone https://github.com/gvitolocs/lucina-jev.git
cd lucina-jev
cargo check
cargo test
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/src/lib.rs](https://github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/src/lib.rs)
- Project README: [github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/README.md](https://github.com/gvitolocs/lucina-jev/blob/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e/README.md)

## Limits and data handling

Very small README and no LICENSE file: `Cargo.toml` declares MIT but no license text was published, so treat the grant as unclear. Not an official TypeSafe SDK.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit a095c8c7955e](https://github.com/gvitolocs/lucina-jev/tree/a095c8c7955ea310cbcc97c8d8c3d5610a1dd02e). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
