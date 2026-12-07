# jev-curate by Akash Priyadarshi (a Rust CLI and Python package that streams Parquet and JSONL training data through Jev rubric questions to keep, drop or score each row)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A dataset sifter for synthetic and pretraining data. It streams Parquet and JSONL rows, prunes obvious junk and secrets locally, then sends each surviving row to Jev with all rubric questions in one request (choice, score and yes/no) and writes five outputs without rewriting the text: clean rows, rejected rows with reasons, errored rows, a per-row audit log and a run manifest with estimated cost. Presets cover reasoning, math, code and RLHF data. A `--dry-run` mode does only the local filtering with no API calls. Benchmarks on the project site use a mock server for throughput.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AkashPriyadarshii/jev-curate) |
| Maintainer | [Akash Priyadarshi](https://github.com/AkashPriyadarshii). Independently curated. |
| Format | Rust CLI (crates.io) with Python bindings (PyPI wheels) |
| Requirements | A TypeSafe API key (read from `TYPESAFE_API_KEY`); Rust or Python to install. |
| License | [MIT](https://github.com/AkashPriyadarshii/jev-curate/blob/451b54d664580b1ae1312a8b3a2e0d90af8147f8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.rs`](https://github.com/AkashPriyadarshii/jev-curate/blob/451b54d664580b1ae1312a8b3a2e0d90af8147f8/src/client.rs) at the pinned commit. |

## When to use

- ML teams cleaning large synthetic or scraped datasets who want typed, per-row quality judgements.
- Mismatch: tiny datasets you can review by hand, or filtering that needs generated rewrites.

## How it works

`src/client.rs` posts each row as `{"text": ...}` state with the preset's questions to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`) with bounded concurrency and retries; `src/filter.rs` turns the probabilities into keep, drop or score decisions. Integration evidence: [`src/client.rs`](https://github.com/AkashPriyadarshii/jev-curate/blob/451b54d664580b1ae1312a8b3a2e0d90af8147f8/src/client.rs).

## Get started

Install from PyPI or crates.io, set your key and filter a dataset with a preset; try `--dry-run` first.

```sh
pip install --pre jev-curate   # or: cargo install jev-curate --version 0.3.0-beta.1
export TYPESAFE_API_KEY=...
jev-curate filter train.parquet --preset reasoning-math --model jev-latest --out ./curated/ --concurrency 32
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project site: [jev-curate.vercel.app/](https://jev-curate.vercel.app/)
- Design notes: [github.com/AkashPriyadarshii/jev-curate/blob/451b54d664580b1ae1312a8b3a2e0d90af8147f8/DESIGN.md](https://github.com/AkashPriyadarshii/jev-curate/blob/451b54d664580b1ae1312a8b3a2e0d90af8147f8/DESIGN.md)

## Limits and data handling

Every row that survives local pruning goes to TypeSafe and costs per call; at dataset scale, budget first with a sample. Throughput figures come from a mock-server benchmark, not live Jev. Beta release.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 451b54d66458](https://github.com/AkashPriyadarshii/jev-curate/tree/451b54d664580b1ae1312a8b3a2e0d90af8147f8). Inspected the README, LICENSE and `src/client.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
