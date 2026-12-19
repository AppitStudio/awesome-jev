# ego-decision

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Jev 1.16 browser decision layer and agent skill for Ego Lite that runs multi-step clicks and navigation from a single goal.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xenstar/ego-decision) |
| Maintainer | [xenstar](https://github.com/xenstar). Independently curated. |
| Format | Node.js browser decision layer and agent skill (MIT) |
| Requirements | Node.js 22+, Ego Lite browser, and a TypeSafe API key (~/.config/typesafe/api_key or TYPESAFE_API_KEY_FILE). |
| License | [MIT](https://github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decider-loop.mjs`](https://github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/decider-loop.mjs) at the pinned commit. |

## When to use

- You want an AI coding agent to delegate multi-step browser tasks to Ego Lite via `@ego-decision` without step-by-step LLM planning.
- You want speculative operation-and-target selection in one TypeSafe System One request per browser step.

## How it works

Takes a plain-language browser goal and drives Ego Lite in a loop (`decider-loop.mjs`), asking Jev 1.16 speculative operation and target questions in a single TypeSafe request per step until `DONE` or `BLOCKED` is selected. Your host coding agent invokes the skill and receives the final state with tabs left open. Integration evidence: [`decider-loop.mjs`](https://github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/decider-loop.mjs).

## Get started

Clone the repository, verify Node.js 22+ and Ego Lite, configure your TypeSafe API key file, and run the CLI or install the skill.

```sh
git clone https://github.com/xenstar/ego-decision.git
cd ego-decision
cp config.example.json config.json
node bin/ego-goal.mjs --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Core Jev 1.16 decision loop: [github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/decider-loop.mjs](https://github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/decider-loop.mjs)
- Benchmark harness and fixture server: [github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/bench/run-skills.mjs](https://github.com/xenstar/ego-decision/blob/01d3185d4db475b22c86c911a4b1e232af90093f/bench/run-skills.mjs)

## Limits and data handling

Sends page state and goal context to TypeSafe during live browser runs; author-reported benchmark numbers (1.91x faster on 8 tasks) were not independently reproduced. Requires local Ego Lite and reads credentials from a key file.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 01d3185d4db4](https://github.com/xenstar/ego-decision/tree/01d3185d4db475b22c86c911a4b1e232af90093f). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
