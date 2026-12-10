# pi-bash-stuck-guard by limoon (a Pi extension where Jev decides whether a long bash command is stuck and should be killed)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An extension for the Pi coding agent that watches `bash` commands started without an explicit `timeout`. After 90 seconds it sends the command, elapsed time, silence and the output tail to a classifier model (Jev 1.14 by default, Gemini Decision 1 as backup), which picks one option: kill now, wait 120, 210 or 510 more seconds, or let it run. The killed command's result tells the agent to rescope or re-run with a timeout. Commands that never finish by design (`tail -f`, `watch`) are exempt, and leading `sleep`s shift the trigger.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tututuhehehe/pi-bash-stuck-guard) |
| Maintainer | [limoon (tututuhehehe)](https://github.com/tututuhehehe). Independently curated. |
| Format | TypeScript Pi extension (npm `pi-bash-stuck-guard` 0.1.1) |
| Requirements | Pi with a provider that exposes a classifier model; defaults are `opencode-go/jev-1.14` (primary) and `opencode-go/gemini-decision-1` (backup). |
| License | [MIT](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/classifier.ts`](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/src/classifier.ts) at the pinned commit. |

## When to use

- Pi sessions where agents start builds, servers or polling loops without a timeout and stall the session.
- Mismatch: commands that already pass `timeout` (ignored by design), or setups with another extension that takes over the `bash` tool.

## How it works

`src/classifier.ts` looks up the configured classifier model in Pi's model registry and sends the run state with the options from `prompt.json`; under-confident answers (below `confidenceMin`) fall through to the backup, and if every round fails the command is killed at trigger + `defaultWaitMs`. Integration evidence: [`src/classifier.ts`](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/src/classifier.ts).

## Get started

Install from npm (or the GitHub repository) and reload Pi; the config file is created on first start.

```sh
pi install npm:pi-bash-stuck-guard
# then /reload in Pi; edit ~/.pi/agent/bash-stuck-guard.json to change models or timings
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (behaviour, configuration): [github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/README.md](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/README.md)
- Classifier prompt: [github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/prompt.json](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/prompt.json)
- Changelog: [github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/CHANGELOG.md](https://github.com/tututuhehehe/pi-bash-stuck-guard/blob/715ed82de2471fc5726c2bd650e79cbe8caeee6e/CHANGELOG.md)

## Limits and data handling

The command line and recent output are sent to the classifier provider. A wrong 'kill now' verdict interrupts a healthy command (the agent is told to re-run with a timeout). Do not combine with other bash-wrapping extensions such as `pi-bg-bash`.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 715ed82de247](https://github.com/tututuhehehe/pi-bash-stuck-guard/tree/715ed82de2471fc5726c2bd650e79cbe8caeee6e). Inspected the README, LICENSE and `src/classifier.ts` at the pinned commit and checked the npm version; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
