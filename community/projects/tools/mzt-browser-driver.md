# browser-driver by Michael Tang (a Playwright service where Jev makes the routine browsing decisions and a planner model takes the hard steps)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A browser-driving service for agents with an HTTP API, a CLI and an MCP adapter. Each step observes the page, asks a reflex model (Jev) to pick from the available actions, acts with Playwright, escalates to a planner model for hard steps and text, and verifies the goal. An allowlist limits navigation, an approval gate pauses before irreversible actions and native confirm dialogs, step and cost caps stop runs, and typed values are masked in the step log. Seven goal scenarios run deterministically in CI with scripted models.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mzt-tang-athena/browser-driver) |
| Maintainer | [Michael Tang](https://github.com/mzt-tang-athena). Independently curated. |
| Format | Node.js service + CLI + MCP adapter (TypeScript, Playwright) |
| Requirements | Node.js and Playwright; for live runs an OpenCode Console key (`OPENCODE_API_KEY`, default reflex model `jev-1.13-free`) or TypeSafe's endpoint via `SYSTEMONE_ENDPOINT`. Without a key both models run as test fakes. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/reflex/systemone.ts`](https://github.com/mzt-tang-athena/browser-driver/blob/5f758134e6698b686613c0a14b7a37fbf5e2eef2/src/reflex/systemone.ts) at the pinned commit. |

## When to use

- Agent builders who want cheap per-step browser decisions with guardrails and a planner fallback.
- Mismatch: a finished product; the web UI and voice input are still listed as later work.

## How it works

`src/reflex/systemone.ts` sends the goal, a fitted page outline and recent steps as typed questions to a System One endpoint, either OpenCode Console's `https://opencode.ai/inference/systemone/v1/systemone` (default) or `https://api.typesafe.ai/v1/systemone`, and picks the best-scoring option; low-confidence or hard steps go to the planner. Integration evidence: [`src/reflex/systemone.ts`](https://github.com/mzt-tang-athena/browser-driver/blob/5f758134e6698b686613c0a14b7a37fbf5e2eef2/src/reflex/systemone.ts).

## Get started

Install, run the tests and the deterministic evals, then try the demo with a key.

```sh
git clone https://github.com/mzt-tang-athena/browser-driver
cd browser-driver && npm install
npm test
npm run eval
npm run demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Evals: [github.com/mzt-tang-athena/browser-driver/tree/5f758134e6698b686613c0a14b7a37fbf5e2eef2/evals](https://github.com/mzt-tang-athena/browser-driver/tree/5f758134e6698b686613c0a14b7a37fbf5e2eef2/evals)
- Env example: [github.com/mzt-tang-athena/browser-driver/blob/5f758134e6698b686613c0a14b7a37fbf5e2eef2/.env.example](https://github.com/mzt-tang-athena/browser-driver/blob/5f758134e6698b686613c0a14b7a37fbf5e2eef2/.env.example)

## Limits and data handling

Page content and the goal are sent to the reflex and planner providers. The demo can read the local OpenCode credential store for a key. The "about ten times" speed and cost claim is the author's and was not checked. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 5f758134e669](https://github.com/mzt-tang-athena/browser-driver/tree/5f758134e6698b686613c0a14b7a37fbf5e2eef2). Inspected the README, the repository root (no licence file) and `src/reflex/systemone.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
