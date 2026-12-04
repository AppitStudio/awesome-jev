# Jev Developer Harness by Marcelo Lopes (an npm toolkit that ranks context, guards shell commands and reviews patches for coding agents with Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An npm package (`jev-dev-harness`, v0.2.20) with an MCP server and CLI for Codex, Claude Code, Cursor, Antigravity and Aider: a context ranker picks the few files that matter, a tool-call guard scores shell commands before they run, a patch reviewer audits diffs for secrets and scope, and a semantic linter runs in CI. The README labels its headline token and latency figures as hypothetical, not measured.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jev-merge-queue-lab/jev-dev-harness) |
| Maintainer | [Marcelo Lopes](https://github.com/celolopes) (jev-merge-queue-lab org). Independently curated. |
| Format | TypeScript npm package (MCP server + CLI) |
| Requirements | Node.js 22+; a TypeSafe API key for live Jev calls. |
| License | [MIT](https://github.com/jev-merge-queue-lab/jev-dev-harness/blob/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/tool-guard/evaluator.ts`](https://github.com/jev-merge-queue-lab/jev-dev-harness/blob/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b/src/tool-guard/evaluator.ts) at the pinned commit. |

## When to use

- Teams running coding agents who want Jev-based command guarding, context ranking and diff review behind one MCP server.
- Mismatch: proven savings; the README's comparison table is hypothetical.

## How it works

`src/tool-guard/evaluator.ts` and `src/cli/provider.ts` call Jev through `@typesafe-ai/sdk` 0.7.0 with typed Noul, Score and Choice questions; the context ranker and patch reviewer use the same provider layer. Integration evidence: [`src/tool-guard/evaluator.ts`](https://github.com/jev-merge-queue-lab/jev-dev-harness/blob/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b/src/tool-guard/evaluator.ts).

## Get started

Run the setup wizard with npx, or install globally.

```sh
npx -y --package=jev-dev-harness jev-dev setup
# or
npm install -g jev-dev-harness && jev-dev setup
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/jev-dev-harness](https://www.npmjs.com/package/jev-dev-harness)
- Jev 1.14 evaluation notes: [github.com/jev-merge-queue-lab/jev-dev-harness/blob/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b/docs/jev/JEV-1.14-EVALUATION.md](https://github.com/jev-merge-queue-lab/jev-dev-harness/blob/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b/docs/jev/JEV-1.14-EVALUATION.md)

## Limits and data handling

Commands, file excerpts and diffs go to TypeSafe. The README's savings table is labelled hypothetical; the repo includes the author's own Jev 1.14 evaluation file.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit e0ae8c93fe25](https://github.com/jev-merge-queue-lab/jev-dev-harness/tree/e0ae8c93fe252ac5169f04e98c68ea8c29e3501b). Inspected the README, LICENSE and `src/tool-guard/evaluator.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
