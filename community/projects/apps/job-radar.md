# Job Radar by Valerii Zhyla (self-hosted job-search workspace where Jev screens out unsuitable postings before a larger model reviews the rest)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted job-search workspace. It collects vacancies through the freehire API, generates the search once from your CV and preferences, and screens every posting against your criteria: Jev does the preliminary screening, a larger model (Luna by default) verifies the promising ones with cited evidence and a short brief, and local ranking sorts them into AI match, needs human review and AI mismatch. Matches land in a private inbox and application tracker with email and Telegram notifications. Runs as three unprivileged Docker containers on SQLite, with a networkless CV-parser sandbox; a hosted instance is also available.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ValeriiZhyla/job-radar) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://jobs.valeriizhyla.com/) |
| Pricing and access | Free source build (MIT); BYOK OpenRouter costs, about $0.001–$0.002 per posting per the README, capped by per-run and monthly USD limits. Hosted instance terms not verified. Checked 2026-12-02. |
| Jev evidence | [`src/job_radar/platform/providers.py`](https://github.com/ValeriiZhyla/job-radar/blob/84f8e56a24e2d88a8c7b526985b7a12e2da84489/src/job_radar/platform/providers.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/ValeriiZhyla/status/2128087496542302536)). |
| Maintainer | [Valerii Zhyla (ValeriiZhyla)](https://github.com/ValeriiZhyla) ([@ValeriiZhyla](https://x.com/ValeriiZhyla) on X). Independently curated. |
| Format | Python web app + worker (Docker Compose) |
| Platform and availability | Self-hosted web app (Docker Compose); hosted instance at jobs.valeriizhyla.com (sign-up). |
| Jev's role | Preliminary screening of each job posting against your CV and criteria, so only promising postings reach the larger model. |
| Requirements | Docker Compose; your own OpenRouter API key (added per account in the app, encrypted); optional SMTP, Google OAuth and Telegram bot. |
| License | [MIT](https://github.com/ValeriiZhyla/job-radar/blob/84f8e56a24e2d88a8c7b526985b7a12e2da84489/LICENSE) |

## When to use

- Job seekers tired of sifting through hundreds of repetitive postings.
- Mismatch: if you do not want your CV and postings sent to OpenRouter.

## How it works

`src/job_radar/platform/providers.py` limits the screening stage to `typesafe/jev-1.14` or `typesafe/jev-1.13` on OpenRouter, and `src/job_radar/platform/evaluation.py` sends that stage to OpenRouter's `systemone` endpoint. Integration evidence: [`src/job_radar/platform/providers.py`](https://github.com/ValeriiZhyla/job-radar/blob/84f8e56a24e2d88a8c7b526985b7a12e2da84489/src/job_radar/platform/providers.py).

## Get started

Copy the env file, start the containers, create an admin user and add your OpenRouter key under Connectors.

```sh
git clone https://github.com/ValeriiZhyla/job-radar && cd job-radar
cp .env.example .env && mkdir -p data
docker compose up --build -d
docker compose exec web job-radar create-user you@example.com --admin   # then open http://localhost:8805
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted instance: [jobs.valeriizhyla.com/](https://jobs.valeriizhyla.com/)
- User guide: [github.com/ValeriiZhyla/job-radar/blob/main/docs/user-guide.md](https://github.com/ValeriiZhyla/job-radar/blob/main/docs/user-guide.md)

## Limits and data handling

Your CV-derived criteria and posting text go to OpenRouter/TypeSafe and the verification model. Postings come from the freehire API.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 84f8e56a24e2](https://github.com/ValeriiZhyla/job-radar/tree/84f8e56a24e2d88a8c7b526985b7a12e2da84489). Inspected the README, LICENSE and `src/job_radar/platform/providers.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
