# laravel-rust-jev

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Unofficial TypeSafe Jev (System One) client crate for Laravel for Rust 0.4 with typed questions and answers, Laravel config, and fakeable HTTP.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/p-palma/laravel-rust-jev) |
| Maintainer | [p-palma](https://github.com/p-palma). Independently curated. |
| Format | Rust crate for Laravel for Rust (MIT) |
| Requirements | Laravel for Rust 0.4, a Rust toolchain, and a TypeSafe API key. |
| License | [MIT](https://github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.rs`](https://github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/src/client.rs) at the pinned commit. |

## When to use

- You build on Laravel for Rust and want to classify tickets or content with Jev using typed questions and probability answers.
- You want Jev calls that work with Laravel's HTTP fakes in tests.

## How it works

Wraps `POST /v1/systemone` with typed questions/answers, Laravel configuration and Laravel's HTTP client, following TypeSafe's OpenAPI spec and Python SDK request shape, error categories and retry policy. Integration evidence: [`src/client.rs`](https://github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/src/client.rs).

## Get started

Add the crate by git tag, publish the config, set your TypeSafe key, and call the client from a Laravel for Rust app.

```sh
# Cargo.toml
laravel-rust-jev = { git = "https://github.com/p-palma/laravel-rust-jev", tag = "v0.2.1" }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/src/client.rs](https://github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/src/client.rs)
- Project README: [github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/README.md](https://github.com/p-palma/laravel-rust-jev/blob/bedb635d81431c09db53625769937f8122466366/README.md)

## Limits and data handling

Not an official TypeSafe SDK. The README says the repository was private at writing; it was public on the review date. Live calls need a TypeSafe key and are billed by TypeSafe; ticket text is sent to api.typesafe.ai.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit bedb635d8143](https://github.com/p-palma/laravel-rust-jev/tree/bedb635d81431c09db53625769937f8122466366). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
