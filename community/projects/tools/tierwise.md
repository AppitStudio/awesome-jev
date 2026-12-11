# tierwise by Tom Harpaz (cache-aware Claude Code tier router where Jev's Choice judges each turn)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A local proxy for Claude Code that routes turns across Haiku, Sonnet, Opus and Fable tiers only when the switch pays for itself: Anthropic's prompt cache is per model, so tierwise downgrades only when projected savings clear the one-time cache-rebuild tax, applies upgrades at natural reset points (session start, `/clear`, `/compact`), and logs every turn's real token cost. TypeSafe Jev's `Choice` primitive is the classifier that judges each turn.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tomhar92/tierwise) |
| Maintainer | [Tom Harpaz (tomhar92)](https://github.com/tomhar92). Independently curated. |
| Format | npm package `tierwise` (Node.js local proxy and launcher, TypeScript) |
| Requirements | Node.js 20+, Claude Code, and a `TYPESAFE_API_KEY` (or any TypeSafe-compatible `/v1/systemone` server via `TYPESAFE_BASE_URL`). The router refuses to start without a key. |
| License | [MIT](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/classify.ts`](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/src/classify.ts) at the pinned commit. |

## When to use

- Cutting Claude Code spend by routing turns between model tiers without throwing away the prompt cache on every switch.
- Mismatch: sessions or codebases whose recent conversation (including file contents read into the session) must not leave the machine for a classifier.

## How it works

`src/classify.ts` uses the official `@typesafe-ai/sdk` `TypeSafeClient` and a `choice` question to pick the tier for a turn; `src/classifyInput.ts` builds the bounded payload (last six messages, strings truncated at 2,000 characters, about 24,000 characters total, images omitted). Integration evidence: [`src/classify.ts`](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/src/classify.ts).

## Get started

Set your TypeSafe key and launch Claude Code through tierwise; the launcher starts the proxy on a loopback port and points Claude Code at it.

```sh
export TYPESAFE_API_KEY=...
npx tierwise            # runs claude through the router
npx tierwise report      # per-session cost report from ./router-ledger.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (cache economics, what leaves your machine, backends): [github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/README.md](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/README.md)
- Design spec: [github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/docs/superpowers/specs/2026-09-19-typesafe-router-design.md](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/docs/superpowers/specs/2026-09-19-typesafe-router-design.md)
- Classifier input builder: [github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/src/classifyInput.ts](https://github.com/tomhar92/tierwise/blob/8b82e0151bdc0a29871f9318bda2b96c33f761d8/src/classifyInput.ts)

## Limits and data handling

Every turn, the last six messages (including tool results and file contents) are sent to TypeSafe's hosted API by default, in addition to normal Anthropic traffic; the caps reduce but do not remove that exposure. Savings figures depend on your sessions; the repo logs real usage so you can check. Third-party `/v1/systemone` servers are untested by the maintainer. npm version 0.2.6 on the review date; the launcher caps autonomous upgrades at Opus unless `ROUTER_MAX_TIER` is set.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 8b82e0151bdc](https://github.com/tomhar92/tierwise/tree/8b82e0151bdc0a29871f9318bda2b96c33f761d8). Inspected the README, LICENSE and `src/classify.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
