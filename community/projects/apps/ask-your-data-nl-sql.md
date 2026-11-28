# Ask Your Data by royharden (plain-English questions to SQL; Jev decides if the question is answerable and picks the tables and columns first)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Two-system natural-language-to-SQL app. Jev checks whether a question can be answered from the schema at all, picks the main table and selects relevant columns; a TypeScript policy with Strict/Balanced/Loose presets refuses, asks for clarification or proceeds; an LLM then writes SQL using only that schema slice and explains the result with a chart. SQL is validated as a single SELECT and runs under a read-only Postgres role with a timeout and row limit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/ask-your-data-nl-sql) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/ask-your-data-nl-sql#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-route/index.ts`](https://github.com/royharden/ask-your-data-nl-sql/blob/fed807cb2976aeb7f2e3dfa8648d6b3550fa55b1/supabase/functions/jev-route/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev is the router before the LLM: answerability, table and column selection; thresholds live in code. |
| Requirements | A Supabase project, a TypeSafe API key and an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Developers building NL-to-SQL who want unanswerable questions refused before an LLM writes a query.
- Mismatch: write queries; only single read-only SELECTs are allowed.

## How it works

`supabase/functions/jev-route/index.ts` calls the TypeSafe System One API (`jev-1.13.0`) with the question and schema; the routing policy then decides whether the `llm` function writes SQL. Integration evidence: [`supabase/functions/jev-route/index.ts`](https://github.com/royharden/ask-your-data-nl-sql/blob/fed807cb2976aeb7f2e3dfa8648d6b3550fa55b1/supabase/functions/jev-route/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app.

```sh
git clone https://github.com/royharden/ask-your-data-nl-sql && cd ask-your-data-nl-sql
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/royharden/ask-your-data-nl-sql#architecture](https://github.com/royharden/ask-your-data-nl-sql#architecture)

## Limits and data handling

Questions and schema slices go to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit fed807cb2976](https://github.com/royharden/ask-your-data-nl-sql/tree/fed807cb2976aeb7f2e3dfa8648d6b3550fa55b1). Inspected the README and `supabase/functions/jev-route/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from the previous run. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
