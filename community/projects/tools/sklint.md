# sklint

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Zero-dependency Go CLI that audits and surgically sanitizes upstream agent `SKILL.md` files using TypeSafe Jev (`jev-1.16.0` default) and deterministic code circuits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/novarii/sklint) |
| Maintainer | [novarii](https://github.com/novarii). Independently curated. |
| Format | CLI (Go, zero external dependencies, MIT) |
| Requirements | Go toolchain and `TYPESAFE_API_KEY` (or another configured provider key). |
| License | [MIT](https://github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/judge/systemone.go`](https://github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/internal/judge/systemone.go) at the pinned commit. |

## When to use

- Auditing upstream `SKILL.md` files for prompt injections, telemetry nags, upsells, or silent self-overwrite loops without rewriting good documentation.
- Running a fast, cache-backed skill sanitizer in CI or before updating third-party agent skills.

## How it works

`sklint` parses Markdown blocks and evaluates them through `internal/judge/systemone.go` and deterministic code circuits. `internal/judge/judge.go` lists `typesafe` (`https://api.typesafe.ai/v1/systemone`, `jev-1.16.0`) first in `BuiltinProviders` and returns `"typesafe"` as the default in `autoDetectProvider()`, while also supporting optional swappable providers (Gemini, OpenRouter, OpenAI, Liquid, Nace, Fastino, Nemotron, Groq, Cerebras, OpenAI-compatible). Results are cached locally by SHA-256. Integration evidence: [`internal/judge/systemone.go`](https://github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/internal/judge/systemone.go).

## Get started

Install or build with Go, set `TYPESAFE_API_KEY`, and run `sklint` on a `SKILL.md` file.

```sh
git clone https://github.com/novarii/sklint.git
cd sklint
go build -o sklint ./cmd/sklint
export TYPESAFE_API_KEY="your-key"
./sklint --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/README.md](https://github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/README.md)
- System One judge driver: [github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/internal/judge/systemone.go](https://github.com/novarii/sklint/blob/204ce273a67fec5e383ce83acb271fe98645efa0/internal/judge/systemone.go)

## Limits and data handling

Markdown blocks from inspected skills are sent to the configured decision provider. Includes optional non-TypeSafe providers alongside the default TypeSafe Jev backend. Author's 100-skill `skills.sh` test numbers were not independently reproduced.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 204ce273a67f](https://github.com/novarii/sklint/tree/204ce273a67fec5e383ce83acb271fe98645efa0). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
