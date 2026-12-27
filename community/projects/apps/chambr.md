# chambr

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Local Mac app where you ask a question, a decision model picks three minds from a catalog of 391 real people, and three models answer in their voices using your Claude, Codex or Antigravity subscription.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hiitsmax/chambr-app) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/hiitsmax/chambr-app](https://github.com/hiitsmax/chambr-app) — source repository; run from source. |
| Pricing and access | Free source build (MIT). Uses your existing Claude, Codex or Antigravity subscriptions for answers; a TypeSafe key is optional but needed for Jev picking. Checked 2026-12-27. |
| Jev evidence | [lib/pick.ts](https://github.com/hiitsmax/chambr-app/blob/49bb952d3d496e70caef4a5dda66f576e35ddd12/lib/pick.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [hiitsmax](https://github.com/hiitsmax). Independently curated. |
| Format | Local Mac app (TypeScript) built from source |
| Platform and availability | macOS; local web app at `http://localhost:4227` from source, or its own Mac app window via pnpm app. |
| Jev's role | Jev gets one yes/no question for each person in the catalog, all in one request; the mode (pragmatic, creative, contrarian, deep, strange) changes the question. Without a Jev key, or if Jev does not answer, a small model reads the whole catalog. |
| Requirements | Node.js and pnpm; Claude, Codex or Antigravity subscription logins; optional JEV/TYPESAFE_API_KEY. |
| License | [MIT](https://github.com/hiitsmax/chambr-app/blob/49bb952d3d496e70caef4a5dda66f576e35ddd12/LICENSE) |

## When to use

- You want several perspectives on one question, answered in the voices of real people.
- You want to reuse subscriptions you already pay for.

## How it works

The local server asks Jev which catalog people fit the question, picks at most one person per category, and sends the question to three models that read each other's answers on each turn.

## Get started

```sh
pnpm install
pnpm dev   # open http://localhost:4227
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/hiitsmax/chambr-app/blob/49bb952d3d496e70caef4a5dda66f576e35ddd12/README.md)
- Jev integration: [lib/pick.ts](https://github.com/hiitsmax/chambr-app/blob/49bb952d3d496e70caef4a5dda66f576e35ddd12/lib/pick.ts)

## Limits and data handling

Answers spend your subscriptions. With Jev, the question and catalog descriptions go to TypeSafe. The app has no login and answers only on the Mac.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 49bb952d3d49](https://github.com/hiitsmax/chambr-app/tree/49bb952d3d496e70caef4a5dda66f576e35ddd12). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
