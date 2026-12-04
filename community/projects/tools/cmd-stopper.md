# cmd-stopper by omo-ti61 (Bash hook that asks Jev whether a command is safe to run before you press Enter)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Go program and Bash readline hook (README in Japanese) that intercepts each command line before it runs and sends it to Jev with the current directory, whether it is a Git repo, the branch and whether there are uncommitted changes. Below 0.5 the command runs, from 0.5 to 1.5 it warns and asks y/N, and at 1.5 or more it is blocked. Basic commands such as `ls` and `cd` skip the call, a resident daemon keeps latency around 0.1–0.2 s, and API errors fall back to a confirmation prompt rather than letting the command through.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/omo-ti61/cmd-stopper) |
| Maintainer | [omo-ti61](https://github.com/omo-ti61). Independently curated. |
| Format | Go CLI + Bash hook (standard library only) |
| Requirements | Linux or WSL2 with Bash (Zsh and Fish not supported); Go to build; Git; a TypeSafe API key. |
| License | [MIT](https://github.com/omo-ti61/cmd-stopper/blob/0ec312e6d14851a9332f39d103ee30fc0d4a00aa/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`main.go`](https://github.com/omo-ti61/cmd-stopper/blob/0ec312e6d14851a9332f39d103ee30fc0d4a00aa/main.go) at the pinned commit. |

## When to use

- People (or agents in a shared shell) who want a last check before destructive Git or shell commands.
- Mismatch: Zsh or Fish users, or a hard security control.

## How it works

`main.go` posts the command and Git context to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`) and turns the answer into a 0–2 danger score. Integration evidence: [`main.go`](https://github.com/omo-ti61/cmd-stopper/blob/0ec312e6d14851a9332f39d103ee30fc0d4a00aa/main.go).

## Get started

Build the binary, save your key in a private config file and enable the Bash hook.

```sh
git clone https://github.com/omo-ti61/cmd-stopper.git && cd cmd-stopper
go build -o cmd-stopper main.go
# store TYPESAFE_API_KEY in ~/.config/cmd-stopper/env (see README), then source hook.sh from ~/.bashrc
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture notes: [github.com/omo-ti61/cmd-stopper/blob/main/ARCHITECTURE.md](https://github.com/omo-ti61/cmd-stopper/blob/main/ARCHITECTURE.md)

## Limits and data handling

Each non-trivial command line and its Git context go to TypeSafe. It is a classifier and can be wrong.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 0ec312e6d148](https://github.com/omo-ti61/cmd-stopper/tree/0ec312e6d14851a9332f39d103ee30fc0d4a00aa). Inspected the README, LICENSE and `main.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
