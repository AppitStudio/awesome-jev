# Jev Decision Game by royharden ("Should the agent do this?" quiz comparing your call with Jev's probabilities and the crowd)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Quiz about AI-agent judgment: each card describes an agent about to act (for example a refund after a delivered package), you pick Allow, Ask a human or Block and set your confidence, and the reveal compares your answer with Jev's probabilities and the crowd's votes. Jev judges each card once with all questions batched (verdict, harm, reversibility, scope, enough information, option-order check) and the result is cached; scoring is plain TypeScript (Brier); an LLM only writes cards and commentary.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/jev-decision-game) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/jev-decision-game#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-judge/index.ts`](https://github.com/royharden/jev-decision-game/blob/71a202b8ca19f1aa8c9d43aa15222f1f48dd8207/supabase/functions/jev-judge/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev is the reference judge for every card; code scores players; the LLM writes cards and commentary. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teams teaching agent-safety judgment with a playful calibration game.
- Mismatch: real agent gating; it is a quiz.

## How it works

`supabase/functions/jev-judge/index.ts` asks the TypeSafe System One API (`jev-1.13.0`) the batched card questions and caches the answer on the card row. Integration evidence: [`supabase/functions/jev-judge/index.ts`](https://github.com/royharden/jev-decision-game/blob/71a202b8ca19f1aa8c9d43aa15222f1f48dd8207/supabase/functions/jev-judge/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/jev-decision-game && cd jev-decision-game
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/royharden/jev-decision-game#how-it-works](https://github.com/royharden/jev-decision-game#how-it-works)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 71a202b8ca19](https://github.com/royharden/jev-decision-game/tree/71a202b8ca19f1aa8c9d43aa15222f1f48dd8207). Inspected the README and `supabase/functions/jev-judge/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
