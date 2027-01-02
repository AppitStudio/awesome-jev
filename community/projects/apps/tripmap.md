# TripMap

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted collaborative travel planner for mainland China that optionally uses Jev to classify expenses, disambiguate places and flag schedule risks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chaofanx/TripMap) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/chaofanx/TripMap](https://github.com/chaofanx/TripMap) — source repository; run from source. |
| Pricing and access | [Source repository](https://github.com/chaofanx/TripMap); self-hosting requires a server and PostgreSQL, and optional AI and travel data providers may charge separately. Checked 2027-01-02. |
| Jev evidence | [server/jev.ts](https://github.com/chaofanx/TripMap/blob/d0c1ddbb28dc6d22761c245585f115bdeee08c43/server/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [chaofanx](https://github.com/chaofanx). Independently curated. |
| Format | Web application |
| Platform and availability | Web; self-hosted, invite-only multi-user application. |
| Jev's role | Optional Jev features enable billing classification, duplicate matching, place disambiguation and schedule-risk checks; a separate language model powers the travel assistant. |
| Requirements | Node.js 26.x, pnpm 10 and PostgreSQL; a TypeSafe key entered under LLM settings for Jev; map access requires internet. |
| License | [AGPL-3.0](https://github.com/chaofanx/TripMap/blob/d0c1ddbb28dc6d22761c245585f115bdeee08c43/LICENSE) |

## When to use

- You plan group trips in mainland China and want a private shared itinerary.
- You want to combine travel planning with expense matching and place disambiguation.

## How it works

Adding a Jev key enables text-based decisions through the System One API, defaulting to jev-1.16.0. The app extracts and geocodes places from travel guides and lets invited members edit itineraries and shared expenses. The server returns errors for rate limits, authentication failures, timeouts and invalid responses.

## Get started

From a checkout, install dependencies and configure the environment:

```sh
pnpm install
cp .env.example .env.local
```

Fill in the PostgreSQL and authentication settings, then initialize and start the app:

```sh
pnpm db:deploy
pnpm dev
```

Open <http://127.0.0.1:5173> and create the first admin account. Add a TypeSafe key under LLM settings to enable Jev; relevant trip data is then sent to TypeSafe and calls may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/chaofanx/TripMap/blob/d0c1ddbb28dc6d22761c245585f115bdeee08c43/README.md)
- Jev integration: [server/jev.ts](https://github.com/chaofanx/TripMap/blob/d0c1ddbb28dc6d22761c245585f115bdeee08c43/server/jev.ts)

## Limits and data handling

Designed for travel in mainland China. Jev is optional. Expense matching removes some identifiers, but names may remain in text sent for analysis. Experimental image analysis is disabled by default. Provider keys saved by an administrator are stored in the database.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit d0c1ddbb28dc](https://github.com/chaofanx/TripMap/tree/d0c1ddbb28dc6d22761c245585f115bdeee08c43). Inspected the upstream README, LICENSE (AGPL-3.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
