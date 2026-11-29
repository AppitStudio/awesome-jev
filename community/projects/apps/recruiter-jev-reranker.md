# Recruiter Search by royharden (retrieve-then-rerank candidate search; Jev judges each shortlisted candidate, you set the weights)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Full-stack demo of candidate search over 40 fictional profiles: a retriever (BM25, pgvector or hybrid) builds a shortlist, then Jev reranks it with explainable sub-scores for skills, seniority, location and domain (one yes/no question per skill). Code combines the sub-scores with weights you move as sliders, re-sorting with no new API calls; an LLM only parses the query and writes short explanations.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/recruiter-jev-reranker) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/recruiter-jev-reranker#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-rerank/index.ts`](https://github.com/royharden/recruiter-jev-reranker/blob/6998cfebc560450a3f86e956caaf72658ff387e3/supabase/functions/jev-rerank/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev judges each candidate against the role; code combines the sub-scores. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Developers building explainable reranking over a shortlist.
- Mismatch: real hiring decisions; the data are fictional and the demo is not an evaluation of people.

## How it works

`supabase/functions/jev-rerank/index.ts` sends one fan-out request per shortlisted candidate to the TypeSafe System One API (`jev-1.13.0`). Integration evidence: [`supabase/functions/jev-rerank/index.ts`](https://github.com/royharden/recruiter-jev-reranker/blob/6998cfebc560450a3f86e956caaf72658ff387e3/supabase/functions/jev-rerank/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/recruiter-jev-reranker && cd recruiter-jev-reranker
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/royharden/recruiter-jev-reranker#architecture](https://github.com/royharden/recruiter-jev-reranker#architecture)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. Candidate data are fictional. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 6998cfebc560](https://github.com/royharden/recruiter-jev-reranker/tree/6998cfebc560450a3f86e956caaf72658ff387e3). Inspected the README and `supabase/functions/jev-rerank/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
