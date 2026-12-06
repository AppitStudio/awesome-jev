# Counsel by M Hadi (silent pre-PR counsel for coding agents: Jev checks the plan and triages the diff before a costlier verifier runs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A zero-dependency Node CLI and MCP server that a coding agent calls before writing code and before opening a pull request. A local scan looks for existing code that already does the job and for untouched callers and sibling registries; Jev then scores the plan (is the why clear, should it reuse something, is it over-engineered) and the diff (intent alignment, bug, security and cross-file regression risk). Only diffs Jev flags go to a fresh-context adversarial verifier (Claude, Codex, Gemini or an OpenAI-compatible model).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mhadifilms/counsel) |
| Maintainer | [M Hadi (Muhammad Hadi Yusufali)](https://github.com/mhadifilms). Independently curated. |
| Format | Node.js 22+ CLI + MCP server (no npm dependencies) with an agent skill |
| Requirements | Node.js 22+ and git; a TypeSafe API key (`TYPESAFE_AI_API_KEY`) for the Jev stages; optionally a Claude, Codex or Gemini CLI or an OpenAI-compatible endpoint for the verifier. |
| License | [MIT](https://github.com/mhadifilms/counsel/blob/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/mhadifilms/counsel/blob/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/src/jev.mjs) at the pinned commit. |

## When to use

- Teams running coding agents unattended who want a cheap check for reinvented code, wrong premises and cross-file misses before a PR.
- Mismatch: a replacement for code review or tests; the Jev scores are a triage signal and the verifier is another model.

## How it works

`src/jev.mjs` posts the plan or diff context with typed score, yes/no and choice questions to `https://api.typesafe.ai/v1/systemone`, and validates the response (the README describes SHA-256 fingerprint caching for repeats); `src/counsel.mjs` turns the scores into proceed, revise or verify. Integration evidence: [`src/jev.mjs`](https://github.com/mhadifilms/counsel/blob/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/src/jev.mjs).

## Get started

Clone and link the CLI, then run the free local reuse scan or the Jev plan check (the README also prints MCP config).

```sh
git clone https://github.com/mhadifilms/counsel.git
cd counsel
npm link
counsel discover "export weekly customer report to csv"   # local, no key
export TYPESAFE_AI_API_KEY=...
counsel init   # prints MCP config and skill install commands
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent skill: [github.com/mhadifilms/counsel/blob/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/skills/counsel/SKILL.md](https://github.com/mhadifilms/counsel/blob/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/skills/counsel/SKILL.md)
- Docs folder: [github.com/mhadifilms/counsel/tree/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/docs](https://github.com/mhadifilms/counsel/tree/5c946fddb8fa2f064b809c21b13cee0a3c6149d6/docs)

## Limits and data handling

Plan text, diffs and nearby repository context go to TypeSafe (and, for flagged diffs, to the verifier backend you choose). Cost-per-run figures are the maintainer's estimates.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 5c946fddb8fa](https://github.com/mhadifilms/counsel/tree/5c946fddb8fa2f064b809c21b13cee0a3c6149d6). Inspected the README, LICENSE and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
