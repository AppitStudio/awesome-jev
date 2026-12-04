# Jev Mail by drichar (local dashboard that scores Gmail threads for urgency with Jev)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local Next.js dashboard that syncs your Gmail and asks Jev a fixed set of typed questions about each thread (who sent it, whether it asks something of you, deadlines and more). Every answer option carries a signed weight, the weighted sum is the thread's score, and threads above a bar (0.45 by default) are worth your attention; click a thread to see how its score was built. It can archive or mark read threads you mark Done, and never sends, drafts or deletes mail.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/drichar/jev-email-classifier) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/drichar/jev-email-classifier#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); Jev calls use your own TypeSafe key. Checked 2026-12-04. |
| Jev evidence | [`src/lib/jev/client.ts`](https://github.com/drichar/jev-email-classifier/blob/73d902a49a680e7db2a4c4439c47181f079ea90a/src/lib/jev/client.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [drichar](https://github.com/drichar). Independently curated. |
| Format | Next.js web app (local) |
| Platform and availability | Local web app on 127.0.0.1 (Next.js, SQLite cache); build from source. |
| Jev's role | Answers the per-thread questions whose weighted probabilities make up the urgency score. |
| Requirements | Node.js and pnpm; a TypeSafe API key; your own Google OAuth client with the Gmail and People APIs enabled. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People with a busy Gmail inbox who want an explainable urgency score on their own machine.
- Mismatch: other mail providers, or a hosted service; it is Gmail-only and local.

## How it works

`src/lib/jev/client.ts` uses `TypeSafeClient` from `@typesafe-ai/sdk`; `src/lib/scoring/run.ts` and `compute.ts` send each thread's questions and combine the answer probabilities with the option weights. Integration evidence: [`src/lib/jev/client.ts`](https://github.com/drichar/jev-email-classifier/blob/73d902a49a680e7db2a4c4439c47181f079ea90a/src/lib/jev/client.ts).

## Get started

Create a TypeSafe key and a Google OAuth client, fill in `.env`, then run the dev server; a demo mode with synthetic data needs no credentials.

```sh
git clone https://github.com/drichar/jev-email-classifier && cd jev-email-classifier
pnpm install
cp .env.example .env   # TYPESAFE_API_KEY, Google OAuth client
pnpm dev               # http://localhost:3000
# or: pnpm demo:seed && pnpm demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How scoring works: [github.com/drichar/jev-email-classifier#how-scoring-works](https://github.com/drichar/jev-email-classifier#how-scoring-works)

## Limits and data handling

Thread content goes to TypeSafe for scoring; mail is cached locally in `data/app.db`. While your Google app is in Testing mode, refresh tokens expire after 7 days. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 73d902a49a68](https://github.com/drichar/jev-email-classifier/tree/73d902a49a680e7db2a4c4439c47181f079ea90a). Inspected the README, licence status (no licence file) and `src/lib/jev/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
