# PatternFlow by Nei Matos (unattended coding-agent loop that copies proven patterns, with Jev as the optional second reading before novel work runs alone)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental "software factory" kit (npm `@patternflow/cli`, 0.1.0) that runs Claude Code, or another coding CLI, in an unattended loop with lanes and gates, building new work by copying what already works in your codebase. A planning role (Sr. PE) assigns each task a lane, and `novel` tasks wait at a human gate. The optional Jev module reads the same evidence without seeing the planner's conclusion and is calibrated on your gate answers: its reading appears from your 10th answer, and after 100 labelled cases you may let a `novel` task run unattended when Jev confirms the planner's lane. The module is off by default.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/neimatos/patternflow) |
| Maintainer | [Nei Matos (neimatos)](https://github.com/neimatos). Independently curated. |
| Format | Node.js CLI and Claude Code plugin (npm `@patternflow/cli`) |
| Requirements | Node.js 20.12+ (22+ for the Jev module); git; Claude Code or another coding CLI; a TypeSafe API key only for the decision module. |
| License | [Apache-2.0](https://github.com/neimatos/patternflow/blob/e0c1b635bcb7e067d8c54341b3974a33ca64c39f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`engine/decisions/lane-router.mjs`](https://github.com/neimatos/patternflow/blob/e0c1b635bcb7e067d8c54341b3974a33ca64c39f/engine/decisions/lane-router.mjs) at the pinned commit. |

## When to use

- Teams experimenting with unattended agent loops who want a calibrated second opinion before novel work runs alone.
- Mismatch: one-off agent sessions; it is a whole workflow kit.

## How it works

`engine/decisions/lane-router.mjs` asks Jev for an independent lane reading through `engine/decisions/client.mjs`, which uses `@typesafe-ai/sdk` with `jev-1.13.0` by default. Integration evidence: [`engine/decisions/lane-router.mjs`](https://github.com/neimatos/patternflow/blob/e0c1b635bcb7e067d8c54341b3974a33ca64c39f/engine/decisions/lane-router.mjs).

## Get started

Install the CLI, initialise a project and opt in to the decision module if you want it.

```sh
npm install -g @patternflow/cli
patternflow init         # explains the Jev module and asks whether to enable it
patternflow decisions on # needs TYPESAFE_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Unattended runs: [github.com/neimatos/patternflow/blob/main/docs/unattended.md](https://github.com/neimatos/patternflow/blob/main/docs/unattended.md)

## Limits and data handling

Task evidence goes to TypeSafe when the module is on. Status is experimental (0.1.0).

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit e0c1b635bcb7](https://github.com/neimatos/patternflow/tree/e0c1b635bcb7e067d8c54341b3974a33ca64c39f). Inspected the README, LICENSE and `engine/decisions/lane-router.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
