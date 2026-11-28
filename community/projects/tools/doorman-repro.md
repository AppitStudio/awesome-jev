# Doorman by Jorge Hermes ("no repro, no entry": reproduces new bug reports in a locked-down Fly.io Sprite; Jev approves each command first)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hacksgiving 2026 GitHub bot that reproduces every new bug report in a locked-down worker Sprite and checks that pull requests claiming a fix actually fix it. A model on Ollama writes and runs the reproduction; before any command runs, Jev gives a typed safety verdict on that command alone (it never sees the bug report), while the worker's no-sudo, registries-only network and memory limits hold if Jev is wrong. It never pushes code.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jhermesn/doorman) |
| Maintainer | [Jorge Hermes](https://github.com/jhermesn). Independently curated. |
| Format | TypeScript GitHub Action + Fly.io Sprites agent |
| Requirements | A Fly.io organization with two Sprites (home and worker), the `sprite` CLI, an Ollama Cloud account and the TypeSafe connector; tested on npm projects. |
| License | [Apache-2.0](https://github.com/jhermesn/doorman/blob/89f7cc850a271dbbfbdd36be5b6eedfb1f68bf89/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/agent/gate.ts`](https://github.com/jhermesn/doorman/blob/89f7cc850a271dbbfbdd36be5b6eedfb1f68bf89/src/agent/gate.ts) at the pinned commit. |

## When to use

- Maintainers of JavaScript/TypeScript repos who want bug reports checked for a working reproduction.
- Mismatch: projects whose bugs can't be shown with a script, or non-npm stacks (untested).

## How it works

`src/agent/gate.ts` uses `@typesafe-ai/sdk` to ask Jev about each proposed shell command and returns allow/deny; `src/agent/screen.ts` screens incoming reports. Integration evidence: [`src/agent/gate.ts`](https://github.com/jhermesn/doorman/blob/89f7cc850a271dbbfbdd36be5b6eedfb1f68bf89/src/agent/gate.ts).

## Get started

Follow the setup in the README to create the two Sprites and add the Action to your repository.

```sh
git clone https://github.com/jhermesn/doorman && cd doorman
npm ci && npm test
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture diagram: [github.com/jhermesn/doorman/blob/main/docs/architecture.drawio.svg](https://github.com/jhermesn/doorman/blob/main/docs/architecture.drawio.svg)

## Limits and data handling

Commands (not reports) go to TypeSafe; report text goes to Ollama. Hackathon project tested on npm projects only.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 89f7cc850a27](https://github.com/jhermesn/doorman/tree/89f7cc850a271dbbfbdd36be5b6eedfb1f68bf89). Inspected the README, LICENSE and `src/agent/gate.ts` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
