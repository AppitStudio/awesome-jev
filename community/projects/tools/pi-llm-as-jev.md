# pi-llm-as-jev by xz-dev (shared judgment service for Pi extensions: Jev when available, a tool-calling LLM otherwise)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi coding-agent extension that gives other extensions one in-process `judge()` service for typed choice, yes/no and score questions about JSON state. It prefers a native Jev classifier, found automatically in the order TypeSafe, OpenRouter, Cloudflare Workers AI, Vercel AI Gateway and OpenCode, and falls back to a discrete LLM backend built on any tool-calling chat model. Stateless by design (no caching); version 2 of its contract removed several earlier fields. Includes a self-contained client file for consumers and a `/llm-as-jev` command to pick models and modes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xz-dev/pi-llm-as-jev) |
| Maintainer | [xz-dev](https://github.com/xz-dev). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | The Pi coding agent; a TypeSafe key (or another provider hosting Jev) for native mode, or any tool-calling chat model for the fallback. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/backend-jev.ts`](https://github.com/xz-dev/pi-llm-as-jev/blob/1c7f70f15e3584680de33a1b27d238499508c394/src/backend-jev.ts) at the pinned commit. |

## When to use

- Pi extension authors who want typed judgments without each extension wiring its own Jev client.
- Mismatch: outside Pi; this is an extension, not a general SDK.

## How it works

`src/backend-jev.ts` selects a Jev classifier from Pi's model registry by provider priority (TypeSafe first) and calls it through Pi's `classify`; `src/index.ts` registers the service, the `/llm-as-jev` command and the LLM fallback. Integration evidence: [`src/backend-jev.ts`](https://github.com/xz-dev/pi-llm-as-jev/blob/1c7f70f15e3584680de33a1b27d238499508c394/src/backend-jev.ts).

## Get started

Add the package to your Pi extensions, then call the service from another extension through the bundled client.

```sh
git clone https://github.com/xz-dev/pi-llm-as-jev
# ~/.pi/agent/settings.json: { "extensions": ["pi-llm-as-jev"] }
# in another extension: import { getJudgmentService } from "./judgment-client.ts"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README consumer quick start: [github.com/xz-dev/pi-llm-as-jev#consumer-quick-start](https://github.com/xz-dev/pi-llm-as-jev#consumer-quick-start)

## Limits and data handling

State and questions go to whichever classifier or chat model is selected. In LLM mode, answers come from a chat model, not Jev, and the README says their probabilities are not measured the same way. Not published to npm (`private` in package.json). No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 1c7f70f15e35](https://github.com/xz-dev/pi-llm-as-jev/tree/1c7f70f15e3584680de33a1b27d238499508c394). Inspected the README, licence status (no licence file) and `src/backend-jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
