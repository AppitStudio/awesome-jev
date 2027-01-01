# Natural Language Logic Interpreter

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Step-through logic interpreter that proves goals from plain-English facts and rules, using Jev to match differently worded sentences.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/narphorium/nl-logic-interpreter) |
| Maintainer | [narphorium](https://github.com/narphorium). Independently curated. |
| Format | TypeScript web app (TypeSafe SDK) |
| Requirements | Node.js and pnpm; TypeSafe and Claude API keys, or compatible local model servers. |
| License | [MIT](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/server/aiUnifier.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/aiUnifier.ts), [src/server/apiPlugin.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/apiPlugin.ts) at the pinned commit. |

## When to use

- You want to explore logical reasoning over paraphrased natural-language facts.
- You want to inspect a step-by-step proof that combines symbolic search with model judgments.

## How it works

The interpreter uses Prolog-style resolution. Jev decides whether sentences express the same fact and which phrase a variable stands for, while a second model, Claude by default, translates plain-English questions into goals. The interface shows a trace of each proof and its solutions. Integration evidence: [src/server/aiUnifier.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/aiUnifier.ts), [src/server/apiPlugin.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/apiPlugin.ts) at the pinned commit.

## Get started

Clone, configure and start:

```sh
git clone https://github.com/narphorium/nl-logic-interpreter.git
cd nl-logic-interpreter
pnpm install
cp .env.example .env
```

Set TYPESAFE_API_KEY and CLAUDE_API_KEY in .env, run pnpm dev and open `http://localhost:3000`. Pick an example program and ask one of its Try questions. Live model calls may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/README.md)
- docs/unification.md: [docs/unification.md](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/docs/unification.md)
- programs: [programs](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/programs)
- Jev integration: [src/server/aiUnifier.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/aiUnifier.ts)
- Jev integration: [src/server/apiPlugin.ts](https://github.com/narphorium/nl-logic-interpreter/blob/3970f092223c64c9569625f87ff995d0859fc6ad/src/server/apiPlugin.ts)

## Limits and data handling

Each failed model answer is retried twice before a run fails. Program facts, rules and questions are sent to the configured providers. Runs are kept in memory and edits to programs are not saved. Local models may prove fewer goals than the hosted defaults.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 3970f092223c](https://github.com/narphorium/nl-logic-interpreter/tree/3970f092223c64c9569625f87ff995d0859fc6ad). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
