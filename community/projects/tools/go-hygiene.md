# go-hygiene

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Zero-dependency Go AST hygiene and duplicate-logic gate with optional Jev semantic triage of flagged findings.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bperin/go-hygiene) |
| Maintainer | [bperin](https://github.com/bperin). Independently curated. |
| Format | Go CLI and static analysis gate (MIT) |
| Requirements | Go toolchain; `TYPESAFE_API_KEY` only for optional `--jev` triage. |
| License | [MIT](https://github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/jev/client.go`](https://github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/internal/jev/client.go) at the pinned commit. |

## When to use

- You want a stdlib-only Go linter that enforces architectural invariants and flags duplicate logic.
- You want optional, bounded and cached Jev triage of borderline duplicate findings.

## How it works

Scans Go code with `go/parser` and `go/ast`; with `--jev` it sends bounded questions to TypeSafe System One (`/v1/systemone`) through `internal/jev/client.go` and caches answers. Integration evidence: [`internal/jev/client.go`](https://github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/internal/jev/client.go).

## Get started

Install or build the binary and run `go-hygiene audit .`; add `--jev` with `TYPESAFE_API_KEY` for semantic triage.

```sh
git clone https://github.com/bperin/go-hygiene.git
cd go-hygiene
go build ./cmd/go-hygiene
./go-hygiene audit .
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/internal/jev/client.go](https://github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/internal/jev/client.go)
- Project README: [github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/README.md](https://github.com/bperin/go-hygiene/blob/dc8274f8967ff9309e9215a54a5c27b1a5e520f0/README.md)

## Limits and data handling

Jev triage is opt-in (`--jev`) and sends code excerpts to TypeSafe, billed per call; offline by default. The README says the API key is never printed or cached.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit dc8274f8967f](https://github.com/bperin/go-hygiene/tree/dc8274f8967ff9309e9215a54a5c27b1a5e520f0). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
