# IssuePilot by Nithin0620 (self-hosted GitHub issue triage where Jev sets category, severity and escalation, with a human review queue)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A self-hosted Next.js and PostgreSQL app that takes GitHub issues from a signed webhook or a form, has Jev classify category, score severity and estimate escalation, then applies labels back on GitHub when confident and holds uncertain or critical issues in a review queue. Includes a metrics dashboard, a labelled evaluation set and Docker/Kubernetes deployment files.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Nithin0620/jev-issuePilot) |
| Maintainer | [Nithin0620](https://github.com/Nithin0620). Independently curated. |
| Format | Web app (Next.js, TypeScript, Prisma) |
| Requirements | Node.js, PostgreSQL (or Docker Compose); `TYPESAFE_API_KEY` for live mode (a local mock classifier runs without one); a GitHub token and webhook secret for label sync. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/src/lib/jev.ts) at the pinned commit. |

## When to use

- Maintainers or small teams who want automatic issue labels with a confidence gate and a review queue they host themselves.
- Mismatch: a ready hosted service; it is a self-built project, and the README's demo login (`admin@issuepilot.local` / `admin123`) must be removed before any real deployment.

## How it works

`src/lib/jev.ts` calls `client.systemOne` from `@typesafe-ai/sdk` (`typesafe/jev-1.13`) with a `choice` category question, a 0–3 `score` for severity and a `noul` escalation question; `src/lib/policy.ts` sends answers under 0.75 confidence, or borderline escalation, to human review. Integration evidence: [`src/lib/jev.ts`](https://github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/src/lib/jev.ts).

## Get started

Start Postgres, copy the env file and run the dev server; without a key it uses the mock classifier.

```sh
git clone https://github.com/Nithin0620/jev-issuePilot.git
cd jev-issuePilot && npm install
cp .env.example .env   # DATABASE_URL, optional TYPESAFE_API_KEY
npx prisma migrate dev && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Evaluation dataset: [github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/data/evaluation-benchmark.json](https://github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/data/evaluation-benchmark.json)
- Policy thresholds: [github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/src/lib/policy.ts](https://github.com/Nithin0620/jev-issuePilot/blob/1360df127e8ea31ae0172d1377a843f44777bcc9/src/lib/policy.ts)

## Limits and data handling

Issue titles and bodies go to TypeSafe in live mode, and labels are written back to GitHub automatically above the confidence threshold. The evaluation numbers come from the bundled dataset. No LICENSE file, so the source is readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 1360df127e8e](https://github.com/Nithin0620/jev-issuePilot/tree/1360df127e8ea31ae0172d1377a843f44777bcc9). Inspected the README, LICENSE status and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
