# dsh-decision by yourtion (Jev judgment layer and tool-risk guardrail for DeepSeek Harness and Pi)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A pnpm monorepo of plugins that add a judgment layer to DeepSeek Harness (dsh) and the Pi coding agent: before a tool call runs, Jev answers typed questions about its risk, and a shared policy turns the probabilities into allow, ask or deny. It starts in `shadow` mode, which only records judgments and approval rates. Jev is the default provider; OpenAI Decisions and OpenRouter adapters are also included. Published on npm as `@techs/dsh-decision`, `@techs/dsh-decision-jev` and `@techs/pi-decision` (0.3.0).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yourtion/dsh-decision) |
| Maintainer | [yourtion](https://github.com/yourtion). Independently curated. |
| Format | dsh / Pi plugins (TypeScript, npm packages) |
| Requirements | Node.js 22.19+, dsh or Pi, and a Vercel AI Gateway key for Jev (or `JEV_API_KEY` with the direct TypeSafe backend). |
| License | [MIT](https://github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/decision-jev/src/index.ts`](https://github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/decision-jev/src/index.ts) at the pinned commit. |

## When to use

- dsh or Pi users who want a probability-gated review of risky tool calls, starting in shadow mode before anything is blocked.
- Mismatch: hosts other than dsh and Pi, or setups that need a provider-neutral policy; the thresholds are calibrated on Jev and the README says they don't transfer automatically to other models.

## How it works

`packages/decision-jev/src/index.ts` is the Jev adapter: it maps the core's binary, categorical and ordinal questions onto System One requests (through Vercel AI Gateway or `api.typesafe.ai` directly) and returns probabilities to `ctx.decision`. The core in `packages/decision` applies the shared tool-risk policy and writes shadow audit traces; `packages/pi-decision` wires the pre-tool-call guardrail into Pi with `PI_DECISION_PROVIDER=jev` as the default. Integration evidence: [`packages/decision-jev/src/index.ts`](https://github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/decision-jev/src/index.ts).

## Get started

Install the published packages into Pi or an existing dsh `web` profile.

```sh
export AI_GATEWAY_API_KEY=...
pi install npm:@techs/pi-decision
# or, for dsh:
dsh plugin --profile web add @techs/dsh-decision @techs/dsh-decision-jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev adapter: [github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/decision-jev/src/index.ts](https://github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/decision-jev/src/index.ts)
- Pi provider selection: [github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/pi-decision/src/spec.ts](https://github.com/yourtion/dsh-decision/blob/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8/packages/pi-decision/src/spec.ts)
- npm package: [www.npmjs.com/package/@techs/dsh-decision](https://www.npmjs.com/package/@techs/dsh-decision)

## Limits and data handling

Tool-call details (tool name, arguments and context) go to the Jev provider for each judgment. Shadow mode is the default; enforcement is opt-in. The README says a direct TypeSafe judgment took about 20 s from Pi in its tests. Pi currently gets only the pre-tool-call guardrail. Version 0.3.0.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit f90fd8b2dd92](https://github.com/yourtion/dsh-decision/tree/f90fd8b2dd920cf815bcfccc28dace842eeb9ef8). Inspected the README, LICENSE and `packages/decision-jev/src/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
