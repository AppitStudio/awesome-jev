# Gemini + Jev Bridge for Codex by helikirmi2 (a local MCP server where Gemini drafts, Jev checks the draft and Codex decides)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A local MCP server that lets Codex hand routine drafting, analysis and code proposals to Gemini through the Antigravity CLI on a Google AI Pro plan, then has Jev check each draft against explicit criteria before Codex reviews, applies and tests the change. It refuses paid Gemini fallbacks (`useG1Credits=false`); Jev uses a separate TypeSafe key. English and Russian guides.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/helikirmi2/codex-gemini-jev-bridge) |
| Maintainer | [helikirmi2](https://github.com/helikirmi2). Independently curated. |
| Format | Node.js MCP server |
| Requirements | Node.js 22+, Codex with local MCP support, Antigravity CLI signed in to a Google AI Pro account, and a TypeSafe API key. |
| License | [MIT](https://github.com/helikirmi2/codex-gemini-jev-bridge/blob/a644f3217441cb94c247d8e0fb0c36689dc442a5/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`core.mjs`](https://github.com/helikirmi2/codex-gemini-jev-bridge/blob/a644f3217441cb94c247d8e0fb0c36689dc442a5/core.mjs) at the pinned commit. |

## When to use

- Codex users with a Google AI Pro plan who want to offload routine drafting and gate it with a cheap Jev check.
- Mismatch: anyone without Antigravity CLI access; Gemini usage depends on Google's plan terms.

## How it works

`core.mjs` posts each Gemini draft and its acceptance criteria to `https://api.typesafe.ai/v1/systemone` and returns Jev's typed verdict to Codex through the MCP tools in `server.mjs`. Integration evidence: [`core.mjs`](https://github.com/helikirmi2/codex-gemini-jev-bridge/blob/a644f3217441cb94c247d8e0fb0c36689dc442a5/core.mjs).

## Get started

Install dependencies, run setup and the local smoke test, then register the server with Codex.

```sh
git clone https://github.com/helikirmi2/codex-gemini-jev-bridge && cd codex-gemini-jev-bridge
npm ci --ignore-scripts
node setup.mjs
node smoke.mjs --local-only
node install.mjs --apply   # writes the Codex MCP config (backs it up first)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- User guide: [github.com/helikirmi2/codex-gemini-jev-bridge/blob/a644f3217441cb94c247d8e0fb0c36689dc442a5/docs/USER_GUIDE.md](https://github.com/helikirmi2/codex-gemini-jev-bridge/blob/a644f3217441cb94c247d8e0fb0c36689dc442a5/docs/USER_GUIDE.md)

## Limits and data handling

Drafts and criteria go to TypeSafe; prompts go to Google through Antigravity CLI under your plan's terms. Independent project, unaffiliated with Google, OpenAI or TypeSafe.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit a644f3217441](https://github.com/helikirmi2/codex-gemini-jev-bridge/tree/a644f3217441cb94c247d8e0fb0c36689dc442a5). Inspected the README, LICENSE and `core.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
