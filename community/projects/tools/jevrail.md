# jevrail by Saman Pandey (a pre-execution guard that asks Jev how likely a coding agent's shell command is to destroy something, then blocks, confirms or allows it)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Go CLI that sits between Claude Code or Codex and the shell as a hook. Before a command runs, deterministic parsing and a tier-0 rule set handle the obvious cases; the rest go to Jev as seven typed questions (destroys uncommitted work, irreversible data loss, touches production, writes outside the project, exfiltrates data and more) with branch and dirty-file context, and the policy turns the probabilities into deny, confirm or allow with a plain-language reason. The model can only tighten a verdict, never loosen it; `explain`, `log`, `eval` and a no-model degraded mode are included. The README says the policy thresholds are still starting guesses.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/samanx10/jevrail) |
| Maintainer | [Saman Pandey](https://github.com/samanx10). Independently curated. |
| Format | Go CLI and agent hook (Claude Code, Codex) |
| Requirements | Go toolchain to build from source, Claude Code or Codex, and a TypeSafe API key (without one it runs deterministic checks only). |
| License | [MIT](https://github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/jev/client.go`](https://github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/internal/jev/client.go) at the pinned commit. |

## When to use

- Developers who let coding agents run shell commands and want a probability-scored check before destructive ones.
- Mismatch: a hard security boundary; it is a guard rail on agent hooks, not a sandbox.

## How it works

`internal/jev/client.go` posts the command, its context and the typed questions to a System One endpoint (`https://api.typesafe.ai` by default, model pinned to `jev-1.13.0` in `internal/config/config.go`); `internal/policy` maps the returned probabilities to a verdict. Integration evidence: [`internal/jev/client.go`](https://github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/internal/jev/client.go).

## Get started

Build it from source, configure your key, then install the hook into your agent.

```sh
git clone https://github.com/samanx10/jevrail && cd jevrail
go install ./cmd/jevrail
jevrail configure
jevrail install      # adds the pre-execution hook
jevrail explain "git reset --hard HEAD~3"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Proofs of live blocks: [github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/PROOFS.md](https://github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/PROOFS.md)
- What it sends: [github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/docs/WHAT_IT_CHECKS.md](https://github.com/samanx10/jevrail/blob/431789c37cbeb185a684f1e7dee1ff5fe4582a01/docs/WHAT_IT_CHECKS.md)
- Project site: [jevrail.samanp.xyz](https://jevrail.samanp.xyz)

## Limits and data handling

Each command that reaches the model tier, with repo context such as branch and dirty-file counts, goes to TypeSafe (docs/WHAT_IT_CHECKS.md lists what is sent). Thresholds are starting guesses per the README; screenshots in PROOFS.md are the maintainer's own. Pre-release; install from source.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 431789c37cbe](https://github.com/samanx10/jevrail/tree/431789c37cbeb185a684f1e7dee1ff5fe4582a01). Inspected the README, LICENSE and `internal/jev/client.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
