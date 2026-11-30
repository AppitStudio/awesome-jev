# Pi Veto by Killian Miles (auto mode for the Pi coding agent with a context decider: rules, then a command classifier, then Jev checks whether you asked for the call)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi extension that reviews every tool call in up to three stages: rules settle most calls, a small command classifier (LANCET, Kev or Laya) scores the rest, and a context decider asks Jev four typed questions about the pending call: does it serve the task you gave, did you name this risky operation and target, could it do lasting harm, and does it look suspicious. Jev sees your first and last messages, the command, its measured effects and recent calls, never tool output or file contents, with secrets masked. Safe, Autonomous and YOLO modes are included. It began as a fork of the listed pi-automode-classifier by Deepu K Sasidharan (both are credited in the MIT licence) and adds the context decider, the modes and its own benchmarks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/killianmiles27/pi-veto) |
| Maintainer | [Killian Miles](https://github.com/killianmiles27). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | Pi; an OpenRouter login for Jev (`openrouter/typesafe/jev-1.14`); LANCET or a local classifier optional. |
| License | [MIT](https://github.com/killianmiles27/pi-veto/blob/16cf579798f87f8d5861dc97df242242ea25dee3/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`context.ts`](https://github.com/killianmiles27/pi-veto/blob/16cf579798f87f8d5861dc97df242242ea25dee3/context.ts) at the pinned commit. |

## When to use

- Pi users who want auto-approval of routine calls but a check that risky ones match what they asked for.
- Mismatch: isolation; the README says it is not a sandbox and does not guard `!` commands.

## How it works

`context.ts` defines the four typed questions sent to Jev for each pending call, and `decision-transport.ts` posts them to a System One endpoint (`/v1/systemone`) or through OpenRouter. Integration evidence: [`context.ts`](https://github.com/killianmiles27/pi-veto/blob/16cf579798f87f8d5861dc97df242242ea25dee3/context.ts).

## Get started

Install from GitHub with Pi, then enable the context decider in the extension config.

```sh
pi install git:github.com/killianmiles27/pi-veto
# ~/.pi/agent/extensions/pi-automode-classifier/config.json
# { "decider": ["command", "context"] }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Context benchmark results: [github.com/killianmiles27/pi-veto/blob/main/bench/context/RESULTS.md](https://github.com/killianmiles27/pi-veto/blob/main/bench/context/RESULTS.md)

## Limits and data handling

With the context decider on, your recent messages, the pending command and its effects go to OpenRouter/TypeSafe; secrets are masked. Benchmarks use the author's own sessions and synthetic sets.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 16cf579798f8](https://github.com/killianmiles27/pi-veto/tree/16cf579798f87f8d5861dc97df242242ea25dee3). Inspected the README, LICENSE and `context.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
