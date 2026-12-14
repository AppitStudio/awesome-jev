# Squad Six by ventsislavnikolov (picks fair 6-a-side office football teams: code builds even splits, Jev judges fairness, players vote)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A small web app for a weekly office game: pick the twelve who turned up and get three team proposals to vote on. Code tries all 462 ways to split twelve players and keeps about ten near-even ones; Jev scores each from one-sided to dead even, flags splits that look stacked and picks the best game; code ranks the answers. Every step is shown on the match page. The interface is in Bulgarian.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ventsislavnikolov/squadsix) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/ventsislavnikolov/squadsix#readme) (source-built; no separate product site verified). |
| Pricing and access | No fee; self-host. Needs a Neon Postgres database, Vercel or another Node host, and your own OpenRouter key for Jev (billed by OpenRouter). Without the key the app falls back to arithmetic only and says so. The README links the author's own live deployment; it was not used for this review. Checked 2026-12-15. |
| Jev evidence | [`src/server/jev-harness.ts`](https://github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/src/server/jev-harness.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [ventsislavnikolov](https://github.com/ventsislavnikolov). Independently curated. |
| Format | Web app (TanStack Start, TypeScript, Postgres) |
| Platform and availability | Self-hosted web app (deployed on Vercel by the author); Bulgarian interface. |
| Jev's role | Judges the fairness of candidate team splits and picks the best one; code does all counting and ranking. |
| Requirements | Node.js with pnpm, a Postgres database (Neon), and `OPENROUTER_API_KEY` for Jev (`~typesafe/jev-latest`). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Groups who play regular pick-up games and want transparent, arguably fair teams with a vote at the end.
- Mismatch: league scheduling or anything beyond twelve players split six against six.

## How it works

`jev-harness.ts` measures candidate splits in code, then asks Jev through TanStack AI's OpenRouter decider to score each split's fairness and pick the best game; code combines the answers and keeps the top three for the vote. Integration evidence: [`src/server/jev-harness.ts`](https://github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/src/server/jev-harness.ts).

## Get started

Copy the env file, fill in the database URL and OpenRouter key, and start the dev server.

```sh
git clone https://github.com/ventsislavnikolov/squadsix.git
cd squadsix
cp .env.example .env.local   # DATABASE_URL, OPENROUTER_API_KEY
pnpm install
pnpm dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Rules and vocabulary: [github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/CONTEXT.md](https://github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/CONTEXT.md)
- Database schema: [github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/db/schema.sql](https://github.com/ventsislavnikolov/squadsix/blob/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c/db/schema.sql)

## Limits and data handling

Player names and admin-entered ratings are sent to OpenRouter (Jev) when teams are proposed; ratings are admin-only in the app. No LICENSE file, so the source is readable but reuse terms are not granted.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit f6d9c0b6bf7d](https://github.com/ventsislavnikolov/squadsix/tree/f6d9c0b6bf7db7107318d77b5ff1951b787fab7c). Inspected the README, LICENSE status and `src/server/jev-harness.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
