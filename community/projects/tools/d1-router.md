# d1-router by 8prct (Go launcher that routes each Claude Code or Codex turn to the cheapest model and effort level, picked by Jev or Microsoft-Decision-1)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

`d1` launches Claude Code or OpenAI Codex behind a small local proxy and sends each new turn to the cheapest model and lowest effort level that can do it. A decision model reads the prompt and picks the tier: TypeSafe Jev (on TypeSafe's API or OpenRouter) or Microsoft-Decision-1. A Go take on jev-router: one binary, every tier, threshold and classifier instruction in a config file, and routing never blocks a turn if the classifier is slow or down.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/8prct/decision1-router) |
| Maintainer | [8prct](https://github.com/8prct). Independently curated. |
| Format | Go CLI and local proxy (macOS, Linux) |
| Requirements | Go 1.27+, `claude` and/or `codex` on your PATH, and an OpenRouter key (both classifiers) or a TypeSafe key (`JEV_API_KEY`, Jev only). Work still runs on your own Claude/Codex logins. |
| License | [MIT](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/config/default.toml`](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/internal/config/default.toml) at the pinned commit. |

## When to use

- Letting a cheap decision model pick the model and effort level per turn in Claude Code or Codex, with the policy in a config file you own.
- Mismatch: long interactive sessions you need guaranteed stable (the README says these, and Jev on TypeSafe's own API, were not yet checked).

## How it works

`internal/config/default.toml` names the classifiers (`jev_model = "jev-latest"` for TypeSafe's API, `typesafe/jev-1.13` on OpenRouter); `d1 route` shows which tier, model and effort a prompt would get without launching anything. Integration evidence: [`internal/config/default.toml`](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/internal/config/default.toml).

## Get started

Build the binary, add a key, dry-run the classifier, then launch your CLI through `d1`.

```sh
git clone https://github.com/8prct/decision1-router.git && cd decision1-router
go build -o ~/.local/bin/d1 ./cmd/d1
mkdir -p ~/.config/d1-router && echo 'JEV_API_KEY=...' > ~/.config/d1-router/env && chmod 600 ~/.config/d1-router/env
d1 route --classifier jev "find the root cause of this deadlock"
d1 claude
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (status, quick start, usage): [github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/README.md](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/README.md)
- Configuration guide: [github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/docs/configuration.md](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/docs/configuration.md)
- Design notes: [github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/docs/design.md](https://github.com/8prct/decision1-router/blob/4c9c724db3ba17a8202a301e9139d6eb8577ce3b/docs/design.md)

## Limits and data handling

Each new prompt goes to the chosen classifier provider (TypeSafe or OpenRouter). Early project: the README lists real single-turn checks through OpenRouter for both classifiers and says Jev on TypeSafe's own API was not yet checked; CLI request formats are not public, so a CLI update can break routing.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 4c9c724db3ba](https://github.com/8prct/decision1-router/tree/4c9c724db3ba17a8202a301e9139d6eb8577ce3b). Inspected the README, LICENSE and `internal/config/default.toml` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
