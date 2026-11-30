# jevpipe by Fabian Both (Unix filter that sends each line, file or record to Jev and keeps the matches, so an agent can judge thousands of items in one command)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Rust CLI that works like grep for meaning: pipe in log lines, commits, files or records, ask a yes/no, choice or score question, and jevpipe sends each item to Jev and prints the matches or the typed results. A map mode returns per-item answers. It ships as an agent skill so coding agents can offload bulk judgments instead of reading everything themselves, with benchmarks in the repository. Dual-licensed MIT or Apache-2.0.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fabianboth/jevpipe) |
| Maintainer | [Fabian Both](https://github.com/fabianboth). Independently curated. |
| Format | Rust CLI (installed with uv or pipx) plus an agent skill |
| Requirements | uv or pipx; a TypeSafe API key. |
| License | [MIT OR Apache-2.0](https://github.com/fabianboth/jevpipe/blob/c57ef6192e8056935131bd32b7264ad6c3e64894/LICENSE-APACHE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/EveryDevAi/status/2127416613679112482)). |
| Jev evidence | [`src/provider.rs`](https://github.com/fabianboth/jevpipe/blob/c57ef6192e8056935131bd32b7264ad6c3e64894/src/provider.rs) at the pinned commit. |

## When to use

- Agents and developers who need fast yes/no or choice judgments over many lines, files or records.
- Mismatch: exact pattern search; use grep for that.

## How it works

`src/provider.rs` selects the Jev provider (TypeSafe at `https://api.typesafe.ai`, default model `jev-latest`, or Jev through OpenRouter) that each item's typed question is sent to; the answers are mapped back to the input lines. Integration evidence: [`src/provider.rs`](https://github.com/fabianboth/jevpipe/blob/c57ef6192e8056935131bd32b7264ad6c3e64894/src/provider.rs).

## Get started

Install the CLI (and optionally the skill), set your key, and pipe text into it.

```sh
uv tool install jevpipe
gh skill install fabianboth/jevpipe jevpipe   # optional agent skill
export TYPESAFE_API_KEY=...
jevpipe --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/fabianboth/jevpipe/tree/main/bench](https://github.com/fabianboth/jevpipe/tree/main/bench)

## Limits and data handling

Every item you pipe in is sent to the configured provider (TypeSafe or OpenRouter).

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit c57ef6192e80](https://github.com/fabianboth/jevpipe/tree/c57ef6192e8056935131bd32b7264ad6c3e64894). Inspected the README, LICENSE and `src/provider.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
