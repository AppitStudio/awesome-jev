# FirstScreen by royharden (landing-page review of what is visible above the fold; Jev scores a persona panel, code does the math)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Paste a URL and a panel of personas (investor, first-time user, designer) grades only the first screen at desktop and mobile sizes on clarity, trust and call to action. Jev answers every persona × rubric score, gap and continue question in one 33-question request; code weights the answers, estimates bounce risk, ranks fixes and draws two heatmaps; an LLM writes only the summary and rewrite ideas from the parsed first screen and Jev's numbers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/firstscreen) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/firstscreen#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-panel/index.ts`](https://github.com/royharden/firstscreen/blob/8a5587302ec70db4cfaf50581f9551af3352c008/supabase/functions/jev-panel/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev scores each persona and rubric; code aggregates; the LLM writes the summary. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Founders and designers wanting a quick first-screen critique with numbers behind it.
- Mismatch: full-page UX audits; only the first screen is judged.

## How it works

`supabase/functions/jev-panel/index.ts` sends the parsed first-screen model to the TypeSafe System One API (`jev-1.13.0`) as one multi-question request; the page is fetched with a passive GET and an SSRF guard. Integration evidence: [`supabase/functions/jev-panel/index.ts`](https://github.com/royharden/firstscreen/blob/8a5587302ec70db4cfaf50581f9551af3352c008/supabase/functions/jev-panel/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/firstscreen && cd firstscreen
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/royharden/firstscreen#how-it-works](https://github.com/royharden/firstscreen#how-it-works)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 8a5587302ec7](https://github.com/royharden/firstscreen/tree/8a5587302ec70db4cfaf50581f9551af3352c008). Inspected the README and `supabase/functions/jev-panel/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
