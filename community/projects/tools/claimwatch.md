# ClaimWatch by Randy Meneses (Hacksgiving agent that watches Medicare billing-rule changes; Jev triages each CMS notice)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hacksgiving 2026 agent on a Fly.io Sprite: Claude Code drives custom Go MCP tools that fetch allowlisted CMS pages, have Jev triage them (is it a PTP edit change, relevant to the clinic, does it need engineering review, is there enough detail), diff rule versions, simulate synthetic claims against old and new rules, and draft an evidence-backed engineering ticket that the owner must confirm before it is published to GitHub. Synthetic data only.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Randym3/claimwatch) |
| Maintainer | [Randy Meneses](https://github.com/Randym3). Independently curated. |
| Format | Go MCP server + CLI for Claude Code on Fly.io Sprites |
| Requirements | Go, Claude Code, and a Fly.io Sprite with the TypeSafe and GitHub connectors. |
| License | [MIT](https://github.com/Randym3/claimwatch/blob/9dad5ff387da63037522cc8bac192123689b9a51/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/classify/classify.go`](https://github.com/Randym3/claimwatch/blob/9dad5ff387da63037522cc8bac192123689b9a51/internal/classify/classify.go) at the pinned commit. |

## When to use

- Health-tech engineers who want to see a decision model triaging regulatory notices with a human approval gate.
- Mismatch: compliance or coding decisions; results are rule-edit simulations, not payment or coverage determinations.

## How it works

`internal/classify/classify.go` sends a bounded public excerpt with Noul/Choice questions to Jev (default `jev-latest`) through the Sprites TypeSafe gateway, caches answers by content hash and enforces a daily call budget with no paid fallback. Integration evidence: [`internal/classify/classify.go`](https://github.com/Randym3/claimwatch/blob/9dad5ff387da63037522cc8bac192123689b9a51/internal/classify/classify.go).

## Get started

Build the Go tools and register them with Claude Code inside a Sprite; see START_HERE.md.

```sh
git clone https://github.com/Randym3/claimwatch && cd claimwatch
make build   # see START_HERE.md and OWNER_SETUP.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Published ticket from the live run: [github.com/Randym3/claimwatch/issues/1](https://github.com/Randym3/claimwatch/issues/1)

## Limits and data handling

Public CMS text goes to TypeSafe. Synthetic claims only; not a HIPAA compliance claim. Live-run figures are the author's.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 9dad5ff387da](https://github.com/Randym3/claimwatch/tree/9dad5ff387da63037522cc8bac192123689b9a51). Inspected the README, LICENSE and `internal/classify/classify.go` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
