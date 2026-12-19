# Gavel (jif)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

Unix pipe filter (`jif`, judge-if) in Rust that works like `grep` by asking Jev a typed yes/no, choice, or score question per record.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/copyleftdev/gavel) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://copyleftdev.github.io/gavel/) |
| Pricing and access | Free source build (dual-licensed Apache-2.0 / MIT); bring your own TypeSafe API key for live filtering. Checked 2026-12-19. |
| Jev evidence | [`crates/gavel-cli/src/live.rs`](https://github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-cli/src/live.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [copyleftdev](https://github.com/copyleftdev). Independently curated. |
| Format | Rust CLI filter (`jif`) and core library (Apache-2.0 OR MIT) |
| Platform and availability | Cross-platform CLI built with Cargo (Rust) |
| Jev's role | Evaluates one typed `noul`, `choice`, or `score` question per input record via Jev; Rust code handles framing, byte/record caps, fail-closed gating, receipts, and offline replay. |
| Requirements | Rust toolchain (`cargo`) and `TYPESAFE_API_KEY` (or `--key-file`) for live Jev calls. |
| License | [Apache-2.0 OR MIT](https://github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/LICENSE-APACHE) |

## When to use

- You want to filter, score, or split log streams, files, or text records in shell pipelines with grep-like exit codes and input order preserved.
- You need hard `--max-records` and `--max-bytes` limits, fail-closed error handling, decision receipts, and byte-for-byte offline replay.

## How it works

`jif` reads records from stdin or files, builds one typed Jev request per record (`crates/gavel-core/src/request.rs`), dispatches concurrent requests via `crates/gavel-cli/src/live.rs`, and emits passing lines, probabilities, or split files while recording replayable receipts. Integration evidence: [`crates/gavel-cli/src/live.rs`](https://github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-cli/src/live.rs).

## Get started

Clone the repository, build with Cargo, export `TYPESAFE_API_KEY` (or pass `--key-file`), and pipe records into `jif`.

```sh
git clone https://github.com/copyleftdev/gavel.git
cd gavel
cargo build --release
./target/release/jif --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live TypeSafe client integration: [github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-cli/src/live.rs](https://github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-cli/src/live.rs)
- Per-record Jev request builder: [github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-core/src/request.rs](https://github.com/copyleftdev/gavel/blob/20591df1d4a6ab9d52ec2707b37b032b27005ce5/crates/gavel-core/src/request.rs)

## Limits and data handling

Sends each input record (up to `--max-bytes`) to TypeSafe in live mode; high-volume streams incur per-token TypeSafe costs. Dual-licensed Apache-2.0 and MIT (`LICENSE-APACHE` and `LICENSE-MIT`).

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 20591df1d4a6](https://github.com/copyleftdev/gavel/tree/20591df1d4a6ab9d52ec2707b37b032b27005ce5). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
