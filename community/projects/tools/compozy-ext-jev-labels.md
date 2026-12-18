# jev-labels (CompozyOS extension)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Go extension for CompozyOS that calls Jev (`typesafe/jev-1.14` via OpenRouter) after each agent turn to set a session's `Type` and `On me` labels.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/compozy/compozy-ext-jev-labels) |
| Maintainer | [compozy](https://github.com/compozy). Independently curated. |
| Format | CompozyOS extension (Go, MIT) |
| Requirements | Go toolchain, CompozyOS, and `OPENROUTER_API_KEY`. |
| License | [MIT](https://github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.go`](https://github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/jev.go) at the pinned commit. |

## When to use

- Automatically categorizing CompozyOS agent sessions (`Type`) and flagging when user action is needed (`On me`) after each turn.
- Testing label classification in `shadow` mode (log-only) before enabling `active` label writes.

## How it works

`jev.go` calls Jev through the OpenRouter Decisions route (defaulting to `typesafe/jev-1.14` in `config.go` with `OPENROUTER_API_KEY` from the environment or a configured dotenv file) and writes or logs session labels in `active`, `shadow`, or `off` mode. Integration evidence: [`jev.go`](https://github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/jev.go).

## Get started

Clone the repository, build with Go, and configure `OPENROUTER_API_KEY` for your CompozyOS installation.

```sh
git clone https://github.com/compozy/compozy-ext-jev-labels.git
cd compozy-ext-jev-labels
go test ./...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/README.md](https://github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/README.md)
- Jev client: [github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/jev.go](https://github.com/compozy/compozy-ext-jev-labels/blob/4700e4e919e7665acd435e4aac40fa7628946123/jev.go)

## Limits and data handling

Session turn summaries are sent to OpenRouter for Jev classification. Requires CompozyOS to run in production; Go tests and live OpenRouter calls were not run on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 4700e4e919e7](https://github.com/compozy/compozy-ext-jev-labels/tree/4700e4e919e7665acd435e4aac40fa7628946123). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
