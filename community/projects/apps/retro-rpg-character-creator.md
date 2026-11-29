# Retro RPG Character Creator by royharden (describe a hero; Jev picks class, alignment and stats from fixed lists, the LLM writes the lore)

[All projects](../README.md) · [Web apps](README.md#web-apps)

8-bit style app: describe a hero in free text or pick a vibe card and get a full character sheet (class, alignment, six stats, HP, a procedurally drawn pixel sprite, lore and name ideas). Jev picks class, alignment and stat levels from fixed lists in one batched request; code turns the probabilities into the sheet (expected values, point-buy normalisation, optional dice flavour); an LLM only writes the backstory, names and portrait description.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/retro-rpg-character-creator) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/retro-rpg-character-creator#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-build/index.ts`](https://github.com/royharden/retro-rpg-character-creator/blob/aa3a50f13feafc002c3cf696a70ac12054284c25/supabase/functions/jev-build/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev makes every choice on the sheet; code does the math; the LLM writes flavour text. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Game developers wanting structured choices from free text without letting an LLM set numbers.
- Mismatch: full game engines; it outputs one character sheet.

## How it works

`supabase/functions/jev-build/index.ts` posts the description to the TypeSafe System One API (`jev-1.13.0`) with all questions batched and a usage cap. Integration evidence: [`supabase/functions/jev-build/index.ts`](https://github.com/royharden/retro-rpg-character-creator/blob/aa3a50f13feafc002c3cf696a70ac12054284c25/supabase/functions/jev-build/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/retro-rpg-character-creator && cd retro-rpg-character-creator
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/royharden/retro-rpg-character-creator#architecture](https://github.com/royharden/retro-rpg-character-creator#architecture)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit aa3a50f13fea](https://github.com/royharden/retro-rpg-character-creator/tree/aa3a50f13feafc002c3cf696a70ac12054284c25). Inspected the README and `supabase/functions/jev-build/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
