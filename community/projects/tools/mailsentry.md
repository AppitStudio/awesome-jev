# mailsentry

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Rust tool that connects to a mailbox over IMAP, classifies mail such as spam with TypeSafe Jev, and moves each message into the folder for its category; includes a CLI, a scheduled sorter and an AWS Lambda build.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/a-miyashita/mailsentry) |
| Maintainer | [a-miyashita](https://github.com/a-miyashita). Independently curated. |
| Format | Rust Cargo workspace (CLI and batch sorter), MIT |
| Requirements | Rust to build, or the distributed binaries; an IMAP account; a TypeSafe API key. |
| License | [MIT](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [crates/mailsentry-core/src/jev_client.rs](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/crates/mailsentry-core/src/jev_client.rs), [docs/specs/03-classification-jev.md](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/docs/specs/03-classification-jev.md) at the pinned commit. |

## When to use

- You want to sort an IMAP mailbox into folders by category with Jev.
- You want a scheduled or Lambda-based mail sorter.

## How it works

crates/mailsentry-core/src/jev_client.rs calls `https://api.typesafe.ai/v1/systemone` to classify each message, and the pipeline moves it to the folder configured for that category. docs/specs/03-classification-jev.md describes the classification. Integration evidence: [crates/mailsentry-core/src/jev_client.rs](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/crates/mailsentry-core/src/jev_client.rs), [docs/specs/03-classification-jev.md](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/docs/specs/03-classification-jev.md) at the pinned commit.

## Get started

```sh
cargo run -p mailsentry-cli -- jev set-key
cargo run -p mailsentry-cli -- jev test
```

See docs/specs/07-user-guide.md for setup with distributed binaries. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/README.md)
- docs/specs/07-user-guide.md: [docs/specs/07-user-guide.md](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/docs/specs/07-user-guide.md)
- Jev integration: [crates/mailsentry-core/src/jev_client.rs](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/crates/mailsentry-core/src/jev_client.rs)
- Jev integration: [docs/specs/03-classification-jev.md](https://github.com/a-miyashita/mailsentry/blob/81517443f35baac1f5f3c15f61b67238629fb046/docs/specs/03-classification-jev.md)

## Limits and data handling

Mail content sent for classification goes to TypeSafe, and calls may incur charges. The README and specs are in Japanese.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 81517443f35b](https://github.com/a-miyashita/mailsentry/tree/81517443f35baac1f5f3c15f61b67238629fb046). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
