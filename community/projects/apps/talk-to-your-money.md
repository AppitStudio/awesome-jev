# Talk-to-Your-Money by royharden (chat-first expense tracker; Jev categorises transactions and routes questions, code does all the maths)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Personal finance agent where you log expenses by text, voice or receipt photo and import CSV or PDF statements. Jev categorises transactions ten at a time with calibrated confidence, low-confidence ones go to a review queue with Jev's top three options, and questions like "where did my money go in September?" are routed by Jev to fixed code-computed queries, so every total and budget number comes from SQL/TypeScript rather than a model.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/talk-to-your-money) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/talk-to-your-money#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-classify/index.ts`](https://github.com/royharden/talk-to-your-money/blob/4e8f468564ecbc500cc0b7196cabaea4a5ea66c7/supabase/functions/jev-classify/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev categorises and routes questions; code computes every number; the LLM only talks. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want expense categorisation with a review queue for unsure cases.
- Mismatch: financial advice; it reports your own numbers only.

## How it works

`supabase/functions/jev-classify/index.ts` sends transaction batches and routing questions to the TypeSafe System One API (`jev-1.13.0`). Integration evidence: [`supabase/functions/jev-classify/index.ts`](https://github.com/royharden/talk-to-your-money/blob/4e8f468564ecbc500cc0b7196cabaea4a5ea66c7/supabase/functions/jev-classify/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/talk-to-your-money && cd talk-to-your-money
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Overview: [github.com/royharden/talk-to-your-money#overview](https://github.com/royharden/talk-to-your-money#overview)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. Transaction descriptions go to TypeSafe. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 4e8f468564ec](https://github.com/royharden/talk-to-your-money/tree/4e8f468564ecbc500cc0b7196cabaea4a5ea66c7). Inspected the README and `supabase/functions/jev-classify/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
