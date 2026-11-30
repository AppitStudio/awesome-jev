# Understudy by winszn labs (personal failover agent for Fly.io Sprites: when a Sprite freezes, Jev helps decide and your work moves to a standby)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Personal agent on its own Fly.io Sprite: a helper on each watched Sprite saves changed files to Box every 30 seconds and sends heartbeats, a standby Sprite sleeps, and when heartbeats or disk writes stop the keeper probes from outside and asks Jev whether the Sprite is frozen, busy, asleep or hit by platform trouble. Fixed thresholds and hard vetoes in code decide; on a step-in it restores files (SHA-256 checked), packages, services and Claude Code or Codex sessions onto the standby and notifies your phone via Pushover, leaving the frozen Sprite alone with a drafted support report. It never copies login keys or deletes your Sprites. Field trials (one run each, one simulated freeze) are documented. Different project from the listed Endgame-Labs Understudy proxy.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/winsznx/understudy) |
| Maintainer | [winsznx](https://github.com/winsznx) (winszn labs). Independently curated. |
| Format | Go services for Fly.io Sprites (keeper, helper, web board) |
| Requirements | The `sprite` CLI and `jq`; a Box account, TypeSafe API key, Ollama API key (paid credits for drafted reports) and Pushover tokens; a Sprites org token; room for two Sprites per watched Sprite plus the keeper. |
| License | [MIT](https://github.com/winsznx/understudy/blob/fd9ed61faf77d47fc9bccaaa32f998f1f169cf06/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/winsznlabs/status/2127287227718029777)). |
| Jev evidence | [`internal/jev/jev.go`](https://github.com/winsznx/understudy/blob/fd9ed61faf77d47fc9bccaaa32f998f1f169cf06/internal/jev/jev.go) at the pinned commit. |

## When to use

- Sprites users who keep real work and coding-agent sessions on a Sprite and want automatic failover.
- Mismatch: general server monitoring outside Fly.io Sprites.

## How it works

`internal/jev/jev.go` sends the probe evidence to System One with `jev-latest` through the Sprites TypeSafe connector; `internal/decide` applies thresholds and vetoes. Integration evidence: [`internal/jev/jev.go`](https://github.com/winsznx/understudy/blob/fd9ed61faf77d47fc9bccaaa32f998f1f169cf06/internal/jev/jev.go).

## Get started

Set up the connectors, create the keeper Sprite and install the keeper, as in the README quick start.

```sh
git clone https://github.com/winsznx/understudy && cd understudy
cp .env.example .env   # UNDERSTUDY_SETUP_* keys
scripts/setup-connectors.sh && scripts/setup-connectors.sh --policies
sprite create understudy-keeper --label understudy-keeper --label understudy-box --skip-console
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Field trials: [github.com/winsznx/understudy/blob/main/docs/field-trials.md](https://github.com/winsznx/understudy/blob/main/docs/field-trials.md)
- Demo film: [youtu.be/ltCf-kNP34c](https://youtu.be/ltCf-kNP34c)

## Limits and data handling

The keeper holds a Sprites org token; probe evidence goes to TypeSafe and report drafts to Ollama Cloud; file saves go to your Box. Results so far come from single runs on a free-plan org.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit fd9ed61faf77](https://github.com/winsznx/understudy/tree/fd9ed61faf77d47fc9bccaaa32f998f1f169cf06). Inspected the README, LICENSE and `internal/jev/jev.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
