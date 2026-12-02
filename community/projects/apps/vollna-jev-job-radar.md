# Vollna → Jev → Jobs board by pokemon225 (self-hosted board that scores incoming Upwork jobs with Jev)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Small Node service that receives new Upwork jobs from a Vollna webhook, stores them in SQLite and asks Jev seven questions about each in one call: is it a software job, which category, complexity, clarity of the brief, client quality, whether the budget fits the scope, and the probability of scam red flags. Jobs below a software threshold are hidden; the rest appear on a small website and JSON API with their scores.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pokemon225/vollna-jev-job-radar) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/pokemon225/vollna-jev-job-radar#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); BYOK TypeSafe costs and your own hosting; Vollna is a separate service. Checked 2026-12-03. |
| Jev evidence | [`src/jev.ts`](https://github.com/pokemon225/vollna-jev-job-radar/blob/d2988bb977e64bc7f493d7b04a2b198c07e49481/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [pokemon225](https://github.com/pokemon225). Independently curated. |
| Format | Node.js web service |
| Platform and availability | Self-hosted web service (Node.js); you deploy it or expose it with a tunnel. |
| Jev's role | Scores each incoming job (software or not, category, complexity, clarity, client quality, budget fit, red flags). |
| Requirements | Node 22+; a TypeSafe API key; a Vollna account with webhook notifications for the jobs feed. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Freelancers who want Upwork leads pre-sorted and scam-flagged before reading them.
- Mismatch: if you do not use Vollna; the service only ingests its webhook.

## How it works

`src/jev.ts` sends all questions (`noul`, `choice` and `score`) in one `POST /v1/systemone` call per job from a background queue with retries; edit `QUESTIONS` there to change what is analysed. Integration evidence: [`src/jev.ts`](https://github.com/pokemon225/vollna-jev-job-radar/blob/d2988bb977e64bc7f493d7b04a2b198c07e49481/src/jev.ts).

## Get started

Install, add your key and webhook token, run it and point a Vollna webhook at it.

```sh
git clone https://github.com/pokemon225/vollna-jev-job-radar && cd vollna-jev-job-radar
npm install
cp .env.example .env    # TYPESAFE_API_KEY, WEBHOOK_TOKEN
npm run dev             # http://localhost:3077
npm run send-sample     # simulate a Vollna webhook
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README question table: [github.com/pokemon225/vollna-jev-job-radar#readme](https://github.com/pokemon225/vollna-jev-job-radar#readme)

## Limits and data handling

Job postings and client details from Vollna go to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit d2988bb977e6](https://github.com/pokemon225/vollna-jev-job-radar/tree/d2988bb977e64bc7f493d7b04a2b198c07e49481). Inspected the README, licence status (no licence file) and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
