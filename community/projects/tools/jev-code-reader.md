# jev by BorisLeMeec (Claude Code plugin that lets Jev read and search your files so the agent doesn't have to)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Claude Code plugin and Go CLI that keeps code out of the agent's context. `jev find` locates code from a plain-language description, `jev ask` checks a yes/no question across many files, and a Read hook narrows reads of large files (400 lines to 80 KB) to about a fifth of the file, centred on the part that answers the current request. The author's paired runs report 30–41% fewer billed input tokens, with wall-clock time roughly unchanged.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/BorisLeMeec/jev) |
| Maintainer | [BorisLeMeec](https://github.com/BorisLeMeec) (Boris Le Méec). Independently curated. |
| Format | Claude Code plugin + Go CLI |
| Requirements | Claude Code, Go 1.22+ (the plugin builds the CLI), and a TypeSafe API key in `TYPE_SAFE_AI_KEY`. |
| License | [MIT](https://github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/agenticgirl/status/2133087227374924189)). |
| Jev evidence | [`internal/typesafe/client.go`](https://github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/internal/typesafe/client.go) at the pinned commit. |

## When to use

- You use Claude Code on large repositories and want fewer file bytes re-sent on every later turn.
- Mismatch: if you need faster sessions (the README says the tools save tokens, not time), or if file contents must not leave your machine.

## How it works

`internal/typesafe/client.go` posts to `api.typesafe.ai/v1/systemone` (`jev-latest`); `find`, `ask` and the Read hook turn file chunks into Choice and Noul questions and keep only the code Jev ranks highest. The hook skips files under 400 lines, refuses files over 80 KB, and never touches a Read that gives an explicit `offset`. Integration evidence: [`internal/typesafe/client.go`](https://github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/internal/typesafe/client.go).

## Get started

Add the plugin marketplace in Claude Code, install the plugin, and set your key.

```sh
claude plugin marketplace add BorisLeMeec/jev
claude plugin install jev@jev
export TYPE_SAFE_AI_KEY=...   # your TypeSafe key
make install && jev probe     # optional: CLI on your PATH, checks the API contract
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/bench/README.md](https://github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/bench/README.md)
- Retrieval results: [github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/bench/RESULTS.md](https://github.com/BorisLeMeec/jev/blob/e81c1d006b8b23a616486610f311039088521d0c/bench/RESULTS.md)
- Third-party summary on X: [x.com/agenticgirl/status/2133087227374924189](https://x.com/agenticgirl/status/2133087227374924189)

## Limits and data handling

Selected file contents are sent to TypeSafe. The Read hook is the one part that can hide code; the author reports 50 of 50 targets kept and adds about 1.25 s per qualifying read. The `find` and `ask` query sets were labelled on private repositories, so only the hook benchmark (Hugo and Prometheus) is reproducible. Benchmarks are the author's; not re-run here. Last push 2026-09-18.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit e81c1d006b8b](https://github.com/BorisLeMeec/jev/tree/e81c1d006b8b23a616486610f311039088521d0c). Inspected the README, LICENSE, bench notes and `internal/typesafe/client.go` at the pinned commit; the plugin was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
