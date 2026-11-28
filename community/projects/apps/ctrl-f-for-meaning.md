# Ctrl+F for Meaning by royharden (vectorless long-document search: Jev points to the exact lines that answer a question)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Load a long document (terms of service, lease, handbook, PDF) and ask a question. Lines are tagged with IDs; Jev picks the line that answers it with a Choice and says whether the document answers it at all with a Noul, using a two-pass section-then-line flow for long documents. An LLM writes a short answer with line citations, and a toggle runs an OpenAI embeddings baseline side by side.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/ctrl-f-for-meaning) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/ctrl-f-for-meaning#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys (OpenAI key for the optional embeddings baseline). Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-search/index.ts`](https://github.com/royharden/ctrl-f-for-meaning/blob/11ca80b29aa7db942cc998c43e6973b383e88206/supabase/functions/jev-search/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions). |
| Jev's role | Jev finds the lines and the "not in this document" signal; code ranks; the LLM only writes the cited answer. |
| Requirements | A Supabase project, a TypeSafe API key and an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Readers of long contracts or policies who want line-cited answers without building a vector index.
- Mismatch: very large corpora; it works one document at a time.

## How it works

`supabase/functions/jev-search/index.ts` sends line-tagged text with `where` (Choice) and `exists` (Noul) questions to the TypeSafe System One API, keeping sections until cumulative probability reaches 0.9 in the two-pass flow. Integration evidence: [`supabase/functions/jev-search/index.ts`](https://github.com/royharden/ctrl-f-for-meaning/blob/11ca80b29aa7db942cc998c43e6973b383e88206/supabase/functions/jev-search/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app.

```sh
git clone https://github.com/royharden/ctrl-f-for-meaning && cd ctrl-f-for-meaning
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/royharden/ctrl-f-for-meaning#how-it-works](https://github.com/royharden/ctrl-f-for-meaning#how-it-works)

## Limits and data handling

Document text goes to TypeSafe and the LLM provider (and OpenAI for the baseline). One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 11ca80b29aa7](https://github.com/royharden/ctrl-f-for-meaning/tree/11ca80b29aa7db942cc998c43e6973b383e88206). Inspected the README and `supabase/functions/jev-search/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from the previous run. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
