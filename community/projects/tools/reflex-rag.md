# reflex-rag by Romain (experiment: a retrieval loop judged by Jev matches an LLM-judged loop at a tenth of the latency)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Pre-registered experiment on agentic RAG over a notes vault: replace the LLM that decides "search again, keep this note, give up" with Jev. On a 60-question held-out split, the Jev-judged loop matched the Claude Haiku 5.5-judged loop at 86.8% context completeness, with retrieval about ten times faster (p50 0.68 s vs 6.45 s) and 58% cheaper per question, but still 2.8 times the cost of simple RAG end to end. A Haiku fallback when Jev finds no answer reaches 88.9%. The hypothesis was written before the Jev config was built.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/romain-cll/reflex-rag) |
| Maintainer | [Romain (romain-cll)](https://github.com/romain-cll). Independently curated. |
| Format | TypeScript experiment harness (Bun) |
| Requirements | Bun; Anthropic, Mistral and TypeSafe API keys to re-run the evaluations (`bun run check` needs no key). |
| License | [MIT](https://github.com/romain-cll/reflex-rag/blob/4ccf03280d3d000c743314726e48e0abeff15f51/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/models/system-one.ts`](https://github.com/romain-cll/reflex-rag/blob/4ccf03280d3d000c743314726e48e0abeff15f51/src/models/system-one.ts) at the pinned commit. |

## When to use

- RAG builders weighing a decision model for loop control instead of an LLM judge.
- Mismatch: a ready-made RAG library; this is a measured experiment.

## How it works

`src/models/system-one.ts` posts the loop's retrieval decisions to `https://api.typesafe.ai/v1/systemone` as typed questions; the eval CLI runs the configs side by side. Integration evidence: [`src/models/system-one.ts`](https://github.com/romain-cll/reflex-rag/blob/4ccf03280d3d000c743314726e48e0abeff15f51/src/models/system-one.ts).

## Get started

Install, index the dev vault and run the configs on the test split.

```sh
git clone https://github.com/romain-cll/reflex-rag && cd reflex-rag
bun install
bun src/cli.ts index corpus/dev/vault
bun src/cli.ts eval --config C --split test --fallback none
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/romain-cll/reflex-rag#readme](https://github.com/romain-cll/reflex-rag#readme)

## Limits and data handling

Notes and questions go to TypeSafe, Anthropic and Mistral during evaluation. Results are the author's own on one corpus.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 4ccf03280d3d](https://github.com/romain-cll/reflex-rag/tree/4ccf03280d3d000c743314726e48e0abeff15f51). Inspected the README, LICENSE and `src/models/system-one.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
