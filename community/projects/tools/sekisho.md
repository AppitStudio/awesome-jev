# Sekisho

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Rust checkpoint for AI agents that scans skills, MCP servers and LLM code for prompt injection and limits what a fooled agent can do, with optional TypeSafe Jev triage of ambiguous findings.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/abhishekbiswas772/sekisho) |
| Maintainer | [abhishekbiswas772](https://github.com/abhishekbiswas772). Independently curated. |
| Format | Rust CLI (Apache-2.0) |
| Requirements | Rust/cargo to install; `TYPESAFE_API_KEY` only for `sekisho triage --send-to-typesafe`. |
| License | [Apache-2.0](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`crates/sekisho/src/triage.rs`](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/crates/sekisho/src/triage.rs) at the pinned commit. |

## When to use

- You want to scan agent skills, MCP servers and LLM application code for injection risks before use.
- You want optional model triage that can reorder a review queue without changing findings.

## How it works

Sekisho scans locally and produces findings. `sekisho triage report.json --send-to-typesafe` sends redacted finding text to TypeSafe Jev (`crates/sekisho/src/triage.rs`), which can reorder the review queue and nothing else. Integration evidence: [`crates/sekisho/src/triage.rs`](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/crates/sekisho/src/triage.rs).

## Get started

```sh
cargo install --locked --git https://github.com/abhishekbiswas772/sekisho sekisho
cd your-project
sekisho scan all
```

Triage with Jev sends redacted findings to TypeSafe. Not run on the review host.

## Examples and demos

- Triage: [github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/crates/sekisho/src/triage.rs](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/crates/sekisho/src/triage.rs)
- Threat model: [github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/docs/threat-model.md](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/docs/threat-model.md)
- Project README: [github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/README.md](https://github.com/abhishekbiswas772/sekisho/blob/594436f246bb3eb1351bcde523ef07f8685fe7c1/README.md)

## Limits and data handling

Jev triage is optional and off by default; scanning itself is local and deterministic. Scan results are not a guarantee that an agent is safe.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 594436f246bb](https://github.com/abhishekbiswas772/sekisho/tree/594436f246bb3eb1351bcde523ef07f8685fe7c1). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
