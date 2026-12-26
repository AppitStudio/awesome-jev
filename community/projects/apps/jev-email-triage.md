# Email triage (toddward)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted TypeScript service that checks one Gmail account every 5 minutes, classifies each new message with Jev, and shows promoted and unsure messages on a shared dashboard page.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/toddward/jev-triage-agent-ts) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [github.com/toddward/jev-triage-agent-ts](https://github.com/toddward/jev-triage-agent-ts) — source repository; run from source. |
| Pricing and access | Free source build, but there is no LICENSE file, so reuse terms are unverified. Needs your own TypeSafe key and Google OAuth client credentials. Checked 2026-12-26. |
| Jev evidence | [src/jev.ts](https://github.com/toddward/jev-triage-agent-ts/blob/140d8e406cca2fddb12a69b9017f733c97e06aec/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [toddward](https://github.com/toddward). Independently curated. |
| Format | Self-hosted Node.js 24 service with a local web dashboard (Podman) |
| Platform and availability | Self-hosted with Podman (container); local web page and dashboard on port 8000. |
| Jev's role | Jev classifies each new message and gives a verdict such as proceed or review; messages Jev is unsure about are marked for review on the dashboard. |
| Requirements | Podman, a TypeSafe API key, Google OAuth client ID and secret for the Gmail account. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want new Gmail messages sorted by Jev and shown on a small review board.
- You want a self-hosted TypeScript example of scheduled Jev email triage.

## How it works

Every 5 minutes the service reads new Gmail messages, sends them to TypeSafe Jev with questions from tuning/questions.toml, stores results, and shows proceed and review items on /dashboard until someone marks them done or dismissed.

## Get started

Build and run with Podman as shown in the [README](https://github.com/toddward/jev-triage-agent-ts#readme); a demo mode shows made-up events separately from real data. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/toddward/jev-triage-agent-ts/blob/140d8e406cca2fddb12a69b9017f733c97e06aec/README.md)
- Jev integration: [src/jev.ts](https://github.com/toddward/jev-triage-agent-ts/blob/140d8e406cca2fddb12a69b9017f733c97e06aec/src/jev.ts)

## Limits and data handling

No LICENSE file. Email content is sent to TypeSafe for classification. The dashboard has no login; the View as names only record who cleared a card.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 140d8e406cca](https://github.com/toddward/jev-triage-agent-ts/tree/140d8e406cca2fddb12a69b9017f733c97e06aec). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
