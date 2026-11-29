# Morning Brief by royharden (daily research agent driven by markdown skills; Jev scores every fetched item before the LLM summarises)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Daily research digest built from markdown "skills" (topic, sources, what counts as relevant, output format). A scheduled Supabase job fetches fresh items for each skill, dedupes them, has Jev score relevance, novelty and quality in batches of ten, ranks them in plain TypeScript, and lets an LLM summarise only the keepers into a published digest page. Ships three example skills and an offline replay of one recorded run per skill.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/daily-research-agent) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/daily-research-agent#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/run-skill/index.ts`](https://github.com/royharden/daily-research-agent/blob/3612627f56a44f2b9ed02d61e1ba2040ecf04f86/supabase/functions/run-skill/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev scores each fetched item; code picks the keepers; the LLM only writes the digest. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want a daily topic digest where a cheap model filters and an LLM only writes the summary.
- Mismatch: real-time alerts; runs are scheduled once a day.

## How it works

`supabase/functions/run-skill/index.ts` posts batched items to the TypeSafe System One API (`jev-1.13.0`) and passes the scores to the ranking code before `write-digest` runs. Integration evidence: [`supabase/functions/run-skill/index.ts`](https://github.com/royharden/daily-research-agent/blob/3612627f56a44f2b9ed02d61e1ba2040ecf04f86/supabase/functions/run-skill/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/daily-research-agent && cd daily-research-agent
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Overview and pipeline: [github.com/royharden/daily-research-agent#overview](https://github.com/royharden/daily-research-agent#overview)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 3612627f56a4](https://github.com/royharden/daily-research-agent/tree/3612627f56a44f2b9ed02d61e1ba2040ecf04f86). Inspected the README and `supabase/functions/run-skill/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
