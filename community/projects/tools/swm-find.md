# swm-find by starkwm (natural-language window search for the swm macOS window manager, powered by Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Describe a window ("the Atlas terminal") and swm-find reads window metadata from a running swm daemon, asks Jev to pick the matching window, and focuses it or brings it to the current Space. Includes an offline evaluation command over recorded snapshots.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/starkwm/swm-find) |
| Maintainer | [starkwm](https://github.com/starkwm). Independently curated. |
| Format | Go CLI (no third-party dependencies) |
| Requirements | macOS with a running `swm` daemon, Go 1.27+ to build, and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [BSD-3-Clause](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/typesafe/client.go`](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/internal/typesafe/client.go) at the pinned commit. |

## When to use

- Keyboard-driven window switching by description for swm users with many windows across Spaces.
- Mismatch: other window managers; it needs swm.

## How it works

`internal/swm/swm.go` collects eligible windows (app name, title, relative Space); `internal/typesafe/client.go` sends them as options with your description to TypeSafe (`jev-1.13.0` by default, `--model` to override), and `internal/actions` runs the swm focus or bring command, with confidence checks before acting. Integration evidence: [`internal/typesafe/client.go`](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/internal/typesafe/client.go).

## Get started

Build, export your key, and try a dry run.

```sh
git clone https://github.com/starkwm/swm-find.git && cd swm-find
make build
export TYPESAFE_API_KEY=<your-api-key>
bin/swm-find match --json 'the Atlas terminal'
bin/swm-find bring --dry-run 'the Atlas terminal'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- CLI reference: [github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/docs/cli.md](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/docs/cli.md)
- Design: [github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/docs/design.md](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/docs/design.md)
- Evaluation cases: [github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/testdata/cases.json](https://github.com/starkwm/swm-find/blob/3fa53015b6a70e2ad4eef1388724ee2913387755/testdata/cases.json)

## Limits and data handling

Your description, app names and window titles go to TypeSafe; exclude apps with `--exclude-app`. macOS only.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 3fa53015b6a7](https://github.com/starkwm/swm-find/tree/3fa53015b6a70e2ad4eef1388724ee2913387755). Inspected the README, LICENSE and `internal/typesafe/client.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
