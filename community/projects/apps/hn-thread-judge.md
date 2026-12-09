# Hacker News Judge by Rishi Raj Jain (a Hacker News reader where Jev reads the most-discussed threads comment by comment and code turns that into one verdict)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Hacker News reader built on Neon Lakebase Postgres with BM25 full-text search. Threads with six or more comments get a Jev verdict strip on the home page: each comment is scored by Jev and the results are combined in code into a per-thread verdict, and a "finding" card is computed live over all judged threads. Any unjudged thread can be judged on demand, and a batch script scores threads offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rishi-raj-jain/hn-thread-judge) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://hnjudge.vercel.app) |
| Pricing and access | Free hosted site, no account; on-demand judging is limited to 10 new threads per IP per day. Self-hosting needs a Neon database and your own TypeSafe key. Checked 2026-12-09 (the site returned HTTP 429 to the review host's automated check). |
| Jev evidence | [`src/lib/judge.ts`](https://github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/src/lib/judge.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Rishi Raj Jain](https://github.com/rishi-raj-jain). Independently curated. |
| Format | Hosted web app (Next.js 16, Neon Postgres, Drizzle) |
| Platform and availability | Hosted Next.js site on Vercel; source runs on Node with a Neon Postgres database. |
| Jev's role | Scores each comment (up to 400 per thread) with typed questions on sentiment toward the article, substance, quotability and open questions; the verdict card is assembled deterministically from those answers. |
| Requirements | Browser for the hosted site. Self-hosting: Node, a Neon Postgres database (`DATABASE_URL_UNPOOLED`) and `TYPESAFE_API_KEY`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Skimming where a busy Hacker News discussion actually landed before reading it.
- Mismatch: moderation or fact-checking; verdicts summarize comment sentiment and substance, not truth.

## How it works

`src/lib/judge.ts` (on-demand `POST /api/judge/:id`) and `scripts/judge-threads.ts` (batch) post each comment with Choice, Score and Noul questions to `https://api.typesafe.ai/v1/systemone` with `jev-latest`, store the answers in nullable `jev_*` columns, and build the thread verdict in code. Integration evidence: [`src/lib/judge.ts`](https://github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/src/lib/judge.ts).

## Get started

Open the hosted site, or clone it, set the database and key, and score threads in bulk.

```sh
git clone https://github.com/rishi-raj-jain/hn-thread-judge
cd hn-thread-judge && npm install
# set DATABASE_URL_UNPOOLED and TYPESAFE_API_KEY in .env
npm run db:judge
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live site: [hnjudge.vercel.app](https://hnjudge.vercel.app)
- Batch scorer: [github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/scripts/judge-threads.ts](https://github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/scripts/judge-threads.ts)
- Judge route: [github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/src/app/api/judge/[id]/route.ts](https://github.com/rishi-raj-jain/hn-thread-judge/blob/fcb39b742c454831995d146ac8d060c6d71529db/src/app/api/judge/[id]/route.ts)

## Limits and data handling

Public Hacker News comments are sent to TypeSafe for scoring. Verdicts are model judgments combined by fixed rules and may misread sarcasm or context. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit fcb39b742c45](https://github.com/rishi-raj-jain/hn-thread-judge/tree/fcb39b742c454831995d146ac8d060c6d71529db). Inspected the README, the repository root (no licence file) and `src/lib/judge.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
