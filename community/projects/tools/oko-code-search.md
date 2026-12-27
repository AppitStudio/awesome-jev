# Oko by Bartlomiej Tyrpien (code search for coding agents with Jev as an optional ranker)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Rust CLI and MCP server that gives Claude Code, Codex, Cursor, OpenCode and Pi a code search that has already found the relevant source, so the agent spends fewer rounds searching and reading files. Local search builds the candidates and a ranking model judges which snippets are relevant: Lupa, an open model that runs locally, by default, or Jev with `oko ranker jev` and a TypeSafe key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bartlomein/oko) |
| Maintainer | [Bartlomiej Tyrpien](https://github.com/bartlomein). Independently curated. |
| Format | Rust CLI + MCP server and agent hooks (Homebrew, release binaries) |
| Requirements | macOS (Apple Silicon or Intel) or Linux (ARM64/x64, glibc 2.35+); no key by default; a TypeSafe API key only if you pick Jev as the ranker. |
| License | [MIT](https://github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/AdithyaLaakso/status/2129190240799580262)). |
| Jev evidence | [`src/ranking.rs`](https://github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/src/ranking.rs) at the pinned commit. |

## When to use

- Coding-agent users on large repos who want fewer search tool calls and smaller contexts, without needing a key unless they pick Jev.
- Mismatch: Windows hosts; releases cover macOS and Linux only.

## How it works

By default Oko ranks with [Lupa](https://huggingface.co/bartlomein/lupa-68m), which it downloads once and runs on your computer. With `oko ranker jev`, `src/ranking.rs` posts candidate snippets to `https://api.typesafe.ai/v1/systemone` (model `jev-latest` by default, overridable with `TYPESAFE_DEFAULT_MODEL`) and orders results by Jev's relevance judgment; `oko setup` writes the per-client MCP or hook config. Integration evidence: [`src/ranking.rs`](https://github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/src/ranking.rs).

## Get started

Install with Homebrew (or the install script) and run setup once per project.

```sh
brew install bartlomein/tap/oko
cd your-project
oko setup --client claude     # or codex, cursor, opencode, pi, all
```

To rank with Jev, run `oko auth login` and `oko ranker jev`. Jev requests contact TypeSafe and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark method and results: [github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/docs/benchmark-results.md](https://github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/docs/benchmark-results.md)
- Privacy notes: [github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/docs/privacy.md](https://github.com/bartlomein/oko/blob/dedd485c35b0653193d73e08b9bf6d232c32908e/docs/privacy.md)

## Limits and data handling

With Jev, query text and candidate code snippets go to TypeSafe for ranking (see the [current privacy doc](https://github.com/bartlomein/oko/blob/main/docs/privacy.md)). With the default ranker, code is not sent anywhere to be ranked. Benchmark figures are the maintainer's own runs.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit dedd485c35b0](https://github.com/bartlomein/oko/tree/dedd485c35b0653193d73e08b9bf6d232c32908e). Inspected the README, LICENSE and `src/ranking.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
