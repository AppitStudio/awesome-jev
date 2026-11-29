# pi-ask-jev by nathanjhahn (standalone ask_jev tool for the Pi coding agent, extracted from ten-levels-of-jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi extension that adds an `ask_jev` tool: the coding agent can have a decision model judge files, captured command output or short context and get typed answers back instead of loading all that evidence into its own context. Extracted and adapted from Level 10 of disler's ten-levels-of-jev (MIT, notice kept); works with TypeSafe directly or a compatible decisions proxy such as OpenRouter.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nathanjhahn/pi-ask-jev) |
| Maintainer | [nathanjhahn](https://github.com/nathanjhahn). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | Node 24+, Pi 1.7.0+, and a TypeSafe key or a proxy exposing the native decision endpoint. |
| License | [MIT](https://github.com/nathanjhahn/pi-ask-jev/blob/8e6ff0e225a1f5cd8d561eecc402d076622ab58a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/core/client.ts`](https://github.com/nathanjhahn/pi-ask-jev/blob/8e6ff0e225a1f5cd8d561eecc402d076622ab58a/src/core/client.ts) at the pinned commit. |

## When to use

- Pi users who want cheap typed checks over large evidence without filling the agent context.
- Mismatch: running alongside the lab's Level 10 extension; both register `ask_jev`.

## How it works

`src/core/client.ts` posts to `https://api.typesafe.ai/v1/systemone` (or OpenRouter's `/api/alpha/decisions`) based on `JEV_BACKEND`, `JEV_BASE_URL` and `JEV_MODEL`; keys are read only from the environment. Integration evidence: [`src/core/client.ts`](https://github.com/nathanjhahn/pi-ask-jev/blob/8e6ff0e225a1f5cd8d561eecc402d076622ab58a/src/core/client.ts).

## Get started

Install it into Pi from GitHub and export your backend settings before starting Pi.

```sh
pi install git:github.com/nathanjhahn/pi-ask-jev
export JEV_BACKEND=typesafe
export JEV_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Upstream lab: [github.com/disler/ten-levels-of-jev](https://github.com/disler/ten-levels-of-jev)

## Limits and data handling

Evidence you pass is sent to TypeSafe or your proxy. Derived from disler/ten-levels-of-jev, which is listed separately.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 8e6ff0e225a1](https://github.com/nathanjhahn/pi-ask-jev/tree/8e6ff0e225a1f5cd8d561eecc402d076622ab58a). Inspected the README, LICENSE, NOTICE.md and `src/core/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
