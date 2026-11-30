# Judge Jev by Blaine Holt (self-hosted app for building Evals from Yes/No, Score and Choice checks and judging any text or JSON state with Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Next.js and Postgres app for writing Evals: a named set of checks (Yes/No, Score or Choice) with instructions, optional criteria and an optional pass marker, grouped in categories and described so MCP clients can pick them. Paste a state (text or JSON) and the app asks Jev every check in one call and shows Pass/Fail per check; the pass marker never goes to the model, and states and results are not saved.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fenrirlabsnl/judge-jev) |
| Maintainer | [Blaine Holt (fenrirlabsnl)](https://github.com/fenrirlabsnl). Independently curated. |
| Format | TypeScript (Next.js) web app with Postgres, run with Docker |
| Requirements | Docker and Task (go-task); a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/judge.ts`](https://github.com/fenrirlabsnl/judge-jev/blob/0199dd7a8bdeab43f87c0f14ab4a07581b2ee575/src/lib/judge.ts) at the pinned commit. |

## When to use

- Teams that want reusable, versioned eval checklists for agent output or documents.
- Mismatch: batch regression runs over datasets; it judges one state at a time.

## How it works

`src/lib/judge.ts` sends every check in one `systemOne` call with `@typesafe-ai/sdk`; `src/lib/decision.ts` turns the probabilities into Pass/Fail. Integration evidence: [`src/lib/judge.ts`](https://github.com/fenrirlabsnl/judge-jev/blob/0199dd7a8bdeab43f87c0f14ab4a07581b2ee575/src/lib/judge.ts).

## Get started

Start the dev stack (Postgres in Docker, Next.js locally) or the full app in Docker.

```sh
git clone https://github.com/fenrirlabsnl/judge-jev && cd judge-jev
task dev   # creates .env.local; add your TypeSafe key
# or: task up   # full app in Docker on :3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Spec: [github.com/fenrirlabsnl/judge-jev/tree/main/spec](https://github.com/fenrirlabsnl/judge-jev/tree/main/spec)

## Limits and data handling

The state you paste is sent to TypeSafe; Evals are stored in your Postgres. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 0199dd7a8bde](https://github.com/fenrirlabsnl/judge-jev/tree/0199dd7a8bdeab43f87c0f14ab4a07581b2ee575). Inspected the README, licence status (no licence file) and `src/lib/judge.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
