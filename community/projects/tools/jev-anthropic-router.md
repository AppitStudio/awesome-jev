# jev-anthropic-router by Aiman Ismail (routes each Claude request to the cheapest capable Anthropic model and effort level using eight Jev judgments)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A TypeScript proxy, CLI and library that asks Jev eight small questions about each Claude request (reasoning depth, expertise, autonomy, answer length, stakes and more) in one call, reads each score at the 80th percentile of Jev's distribution so uncertainty pushes it up a tier, and maps the result onto Haiku 5.5 → Sonnet 5.5 → Opus 5.5 → Fable 5.2 plus an `output_config.effort` level. Conversations never move down a tier, tool-result turns reuse the current model without calling Jev, and `run --verify` asks Jev whether an answer looks incomplete or wrong before retrying one tier up. If Jev errors or takes over 2.5 s it falls back to Sonnet 5.5.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aimanismailwork/jev-anthropic-router) |
| Maintainer | [Aiman Ismail](https://github.com/aimanismailwork). Independently curated. |
| Format | Node 22+ CLI, local Anthropic-compatible proxy and library |
| Requirements | Node 22 or newer, a TypeSafe API key, and an Anthropic API key (or a Claude Code login) to actually call Claude. |
| License | [MIT](https://github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/judgments.ts`](https://github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/src/judgments.ts) at the pinned commit. |

## When to use

- Teams spending on Claude who want each request sent to the cheapest model and effort that should handle it.
- Mismatch: non-Anthropic stacks; the tier ladder is Anthropic-only.

## How it works

`src/judgments.ts` uses `@typesafe-ai/sdk` `systemOne` with `noul`, `choice` and `score` questions; `src/policy.ts` and `src/router.ts` turn the probabilities into a tier and effort. The README's example decision reports `jev-1.14.0` at about 1,700 tokens per request. Integration evidence: [`src/judgments.ts`](https://github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/src/judgments.ts).

## Get started

Clone and build it, set your keys, then try a routing decision or start the local proxy and point an Anthropic SDK at it with model `jev-auto`.

```sh
git clone https://github.com/aimanismailwork/jev-anthropic-router && cd jev-anthropic-router
npm install && npm run build
export TYPESAFE_API_KEY=...
node dist/cli.js route "Write a Python function that reverses a linked list, with tests."
node dist/cli.js serve      # 127.0.0.1:8787, model jev-auto
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Design and requirements: [github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/docs/PRD.md](https://github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/docs/PRD.md)
- Routing eval set: [github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/data/routing-eval.jsonl](https://github.com/aimanismailwork/jev-anthropic-router/blob/b3f361c929798ff18cd484b269feacf29a73645f/data/routing-eval.jsonl)

## Limits and data handling

Each routed request's content goes to TypeSafe for the judgment, then to Anthropic. The proxy forwards the client's own Anthropic key and holds none. Routing quality is the maintainer's own eval (`data/routing-eval.jsonl`); savings depend on your traffic.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit b3f361c92979](https://github.com/aimanismailwork/jev-anthropic-router/tree/b3f361c929798ff18cd484b269feacf29a73645f). Inspected the README, LICENSE and `src/judgments.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
