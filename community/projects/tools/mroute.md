# mroute

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Go CLI that classifies a coding prompt with TypeSafe Jev (`https://api.typesafe.ai/v1/systemone`) to pick a coding CLI (`claude`, `opencode`, `codex`), model, and effort level for a one-shot run.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/alaborderie/jev-model-router) |
| Maintainer | [alaborderie](https://github.com/alaborderie). Independently curated. |
| Format | CLI (Go 1.27.1+, MIT) |
| Requirements | Go 1.27.1+, at least one authenticated coding CLI (`claude`, `opencode`, or `codex`), and `TYPESAFE_API_KEY` for Jev classification (offline heuristics fallback available without a key). |
| License | [MIT](https://github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/classifier/jev.go`](https://github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/internal/classifier/jev.go) at the pinned commit. |

## When to use

- Selecting the right coding CLI, model, and effort level per one-shot task instead of paying max-effort costs on mechanical edits.
- Inspecting routing decisions, confidence, and fallback reasons (`mroute route`, `mroute explain`, `mroute log`) before launching an engine.

## How it works

`internal/classifier/jev.go` sends a bounded prompt preview to `https://api.typesafe.ai/v1/systemone` using `TYPESAFE_API_KEY` to classify the prompt against your target catalogue in `~/.config/mroute/config.toml`. Without `TYPESAFE_API_KEY`, `mroute init` falls back to an offline heuristics classifier. It does not proxy provider APIs or store engine credentials. Distinct from the existing `jev-model-router` listing and from the DSH plugin `dsh-jev-model-router`. Integration evidence: [`internal/classifier/jev.go`](https://github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/internal/classifier/jev.go).

## Get started

Install `mroute` with `go install`, run `mroute init`, and test `mroute route` with `TYPESAFE_API_KEY` set.

```sh
go install github.com/alaborderie/jev-model-router/cmd/mroute@latest
export TYPESAFE_API_KEY="your-key"
mroute init
mroute route "Explain this error"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/README.md](https://github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/README.md)
- Jev classifier: [github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/internal/classifier/jev.go](https://github.com/alaborderie/jev-model-router/blob/45a33e1eb7f8b8437277ff92f70404f4c43b5e20/internal/classifier/jev.go)

## Limits and data handling

One-shot launcher only; does not switch models inside an active conversation. Sends a bounded prompt preview to TypeSafe when the `jev` classifier is active. Not installed or run live on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 45a33e1eb7f8](https://github.com/alaborderie/jev-model-router/tree/45a33e1eb7f8b8437277ff92f70404f4c43b5e20). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
