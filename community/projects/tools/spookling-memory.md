# Spookling Memory by Spookling (long-term memory for Claude Code and Codex where Jev can decide every memory gate)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A memory plugin for Claude Code and Codex: a word-for-word log that is never edited, facts with dates so an old value closes itself, and a timeline built by code. At install you pick the tagger; with the default option a cheap router model points at words and Jev decides every gate with Choice and Noul answers, taking a yes only at 0.8 probability or higher. Published as `spookling` 0.2.8 in early access.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Spookling/spookling-memory) |
| Maintainer | [Spookling](https://github.com/Spookling). Independently curated. |
| Format | Node CLI + Python memory server + agent hooks |
| Requirements | Node.js (npx) and an OpenRouter key for the Jev tagger option (or Haiku 4.5, or a Codex subscription). |
| License | [Source-available, all rights reserved (not open source)](https://github.com/Spookling/spookling-memory/blob/f918c9ef55fd8e36807d92a62352c65fdb2a5ce1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/thatsallsal/status/2128887411224571939)). |
| Jev evidence | [`server/spookling_memory/core/jev.py`](https://github.com/Spookling/spookling-memory/blob/f918c9ef55fd8e36807d92a62352c65fdb2a5ce1/server/spookling_memory/core/jev.py) at the pinned commit. |

## When to use

- Claude Code or Codex users who want dated, never-edited memory with a cheap probabilistic gate on what gets kept.
- Mismatch: anyone who needs an open-source licence; the source is published for reading and running only.

## How it works

`server/spookling_memory/core/jev.py` sends gate questions to `typesafe/jev-1.14` on OpenRouter and applies the probability thresholds; `core/decisions.py` and `core/facts.py` use the answers to keep or close facts. Integration evidence: [`server/spookling_memory/core/jev.py`](https://github.com/Spookling/spookling-memory/blob/f918c9ef55fd8e36807d92a62352c65fdb2a5ce1/server/spookling_memory/core/jev.py).

## Get started

Run the install wizard in your project and pick Jev as the tagger.

```sh
npx spookling init
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README benchmark and Show-Your-Work section: [github.com/Spookling/spookling-memory#readme](https://github.com/Spookling/spookling-memory#readme)

## Limits and data handling

Chat excerpts go to OpenRouter (Jev) or the tagger you choose. Benchmark numbers in the README are the vendor's own. The LICENSE allows reading and running the plugin as distributed; no copying, modification or redistribution.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit f918c9ef55fd](https://github.com/Spookling/spookling-memory/tree/f918c9ef55fd8e36807d92a62352c65fdb2a5ce1). Inspected the README, LICENSE and `server/spookling_memory/core/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
