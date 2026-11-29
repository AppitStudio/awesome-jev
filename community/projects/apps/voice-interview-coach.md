# Voice Interview Coach by royharden (mock job interviews; Jev detects when you finished speaking and scores answers on STAR)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Browser voice app for mock interviews: it speaks a question, listens, and uses Jev on the live transcript as a semantic end-of-turn detector so it does not cut you off during a pause. After each answer Jev scores it on a STAR rubric, plain code decides whether a follow-up is needed, and an LLM writes the follow-up question and the final feedback.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/voice-interview-coach) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/voice-interview-coach#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev/index.ts`](https://github.com/royharden/voice-interview-coach/blob/361da53d0993ebe731dfdab1878012257fc38a22/supabase/functions/jev/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev listens for end of turn and scores answers; code decides; the LLM talks. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Job seekers practising spoken answers with structured feedback.
- Mismatch: browsers without Web Speech API support.

## How it works

`supabase/functions/jev/index.ts` calls the TypeSafe System One API (`jev-1.13.0`) for end-of-turn and STAR scoring questions. Integration evidence: [`supabase/functions/jev/index.ts`](https://github.com/royharden/voice-interview-coach/blob/361da53d0993ebe731dfdab1878012257fc38a22/supabase/functions/jev/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/voice-interview-coach && cd voice-interview-coach
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/royharden/voice-interview-coach#architecture](https://github.com/royharden/voice-interview-coach#architecture)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. Transcripts go to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 361da53d0993](https://github.com/royharden/voice-interview-coach/tree/361da53d0993ebe731dfdab1878012257fc38a22). Inspected the README and `supabase/functions/jev/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
