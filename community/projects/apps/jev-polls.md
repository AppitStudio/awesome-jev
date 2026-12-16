# Jev Polls by gm2211 (local workspace for synthetic-persona studies where Jev answers every question for every profile)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A local visual workspace for virtual research cohorts: generate and edit synthetic personas, build multi-phase studies where each phase asks one question to a cohort, connect outputs to later phases, and review weighted probability distributions, segment breakdowns and run comparisons. A CLI and MCP tools let existing agents prepare and start studies; `run_study` always asks first because it spends TypeSafe usage.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gm2211/jev-polls) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/gm2211/jev-polls#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build with no LICENSE file; TypeSafe usage is billed to your key, and each run shows a request budget and estimated cost before it starts. Checked 2026-12-16. |
| Jev evidence | [`src/provider.ts`](https://github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/src/provider.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [gm2211](https://github.com/gm2211). Independently curated. |
| Format | Local web app + CLI + MCP server (TypeScript) |
| Platform and availability | Local web workspace (Node 22+) with a CLI and MCP server; the TypeSafe key is saved in the macOS Keychain. Optional password-protected Render demo. |
| Jev's role | Respondent: Jev answers each phase's Choice, Score and Noul questions for every synthetic profile through the official TypeSafe SDK. Drafting uses your installed Codex or Claude CLI (or another provider), never Jev. |
| Requirements | Node 22+, a TypeSafe key, and optionally an installed Codex or Claude CLI for drafting. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want to explore how differently described audiences might answer a question before running a real survey.
- Mismatch: if you need real survey data; the README says synthetic profiles are not independent surveyed humans.

## How it works

`src/provider.ts` batches all questions for a profile into one request through `@typesafe-ai/sdk`, with a global concurrency limit, request budget, retries, an exact-response cache and resumable runs. Normal runs have no mock fallback; a failed respondent fails the stage. Integration evidence: [`src/provider.ts`](https://github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/src/provider.ts).

## Get started

Install, build and start the workspace, then connect your TypeSafe key from the browser.

```sh
git clone https://github.com/gm2211/jev-polls
cd jev-polls
npm install
npm run build
npm start   # http://127.0.0.1:4181/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent guide: [github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/docs/agent-guide.md](https://github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/docs/agent-guide.md)
- Contract: [github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/CONTRACT.md](https://github.com/gm2211/jev-polls/blob/6ce12413b231e62f5da85b136e9de65fc8194624/CONTRACT.md)

## Limits and data handling

Results are modelled, not measured: synthetic personas and their weights are assumptions. Persona text and questions go to TypeSafe; drafting prompts go to your chosen CLI or provider. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 6ce12413b231](https://github.com/gm2211/jev-polls/tree/6ce12413b231e62f5da85b136e9de65fc8194624). Inspected the README, repository root (no LICENSE file), package.json and `src/provider.ts` at the pinned commit; the workspace was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
