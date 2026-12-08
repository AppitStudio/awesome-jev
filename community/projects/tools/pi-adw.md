# pi-adw by Sam Lyndon (a verification gate for the Pi coding agent: Jev rates the goal's scope and risk and scores review readiness)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Pi coding-agent extension that adds an `adw(goal, verifyCommand?)` tool and an `/adw` command to call before declaring a goal done. In one call it has Jev classify the goal's scope and risk, runs the verify command (auto-detected from `package.json`, `Cargo.toml` or pytest config when you don't give one) with a timeout and process-group kill, reports the staged and unstaged diff stat, and has Jev score review readiness. A timed-out or aborted run is always `fail`; it never plans or edits code. Without a key the Jev steps are skipped.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Saml1211/pi-adw) |
| Maintainer | [Sam Lyndon](https://github.com/Saml1211). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | The Pi coding agent, Bun for the tests, and a TypeSafe key (`TYPESAFE_API_KEY` or `~/.pi/agent/pi-jev.json`) for the Jev steps. No install command is documented; load it from a checkout. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`index.ts`](https://github.com/Saml1211/pi-adw/blob/18601c1cd7cd8edbc6a85dbb569f88f2652cfa1e/index.ts) at the pinned commit. |

## When to use

- Pi users who want a single end-of-task check that runs the tests and gets a second opinion on risk and review readiness.
- Mismatch: other coding agents; the extension targets Pi's extension API.

## How it works

`index.ts` posts the goal, diff stat and verify result to `https://api.typesafe.ai/v1/systemone` with model `jev-latest`, once for scope/risk and once for review readiness, and adds the answers to the report next to the verify result. Integration evidence: [`index.ts`](https://github.com/Saml1211/pi-adw/blob/18601c1cd7cd8edbc6a85dbb569f88f2652cfa1e/index.ts).

## Get started

Clone the extension, set your key, and load it in Pi; run its own tests with Bun.

```sh
git clone https://github.com/Saml1211/pi-adw
cd pi-adw && bun run test.ts
export TYPESAFE_API_KEY=...
# in Pi: /adw <goal>
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tests: [github.com/Saml1211/pi-adw/blob/18601c1cd7cd8edbc6a85dbb569f88f2652cfa1e/test.ts](https://github.com/Saml1211/pi-adw/blob/18601c1cd7cd8edbc6a85dbb569f88f2652cfa1e/test.ts)
- Pi coding agent: [github.com/earendil-works/pi](https://github.com/earendil-works/pi)

## Limits and data handling

The goal text and diff stat are sent to TypeSafe when a key is set. `verifyCommand` runs with the same trust as the agent's own shell. On Windows stray background processes are not detected. The repository has no licence file (its `package.json` declares MIT), so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 18601c1cd7cd](https://github.com/Saml1211/pi-adw/tree/18601c1cd7cd8edbc6a85dbb569f88f2652cfa1e). Inspected the README, the repository root (no licence file) and `index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
