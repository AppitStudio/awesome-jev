# LinkedIn Clean Feed by lautigrz (an Edge and Chrome extension that uses Jev to collapse LinkedIn feed noise and keep job opportunities)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Spanish-language Manifest V3 extension that cleans the LinkedIn feed as you scroll. Each visible post is classified by Jev into 11 categories with signals such as active hiring, recruiter posts, remote or hybrid work, skills and engagement bait; noise collapses into a slim dark bar you can expand, re-hide or send to LinkedIn as "Not interested", while job offers and useful posts stay visible with a label. Strict, professional and other filter modes decide what is shown, and a usage tab tracks Jev tokens, estimated cost, latency and cache savings.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lautigrz/clean-feed-linkedin) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/lautigrz/clean-feed-linkedin#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); Jev calls are billed to your own TypeSafe account, and the popup shows tokens, estimated USD and cache savings. Checked 2026-12-10. |
| Jev evidence | [`backend/src/services/jev.ts`](https://github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/backend/src/services/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [lautigrz](https://github.com/lautigrz). Independently curated. |
| Format | Browser extension (TypeScript, Vite) + local Node backend |
| Platform and availability | Microsoft Edge or Google Chrome (Manifest V3, loaded unpacked) on linkedin.com, plus a local Node backend. |
| Jev's role | Classifier: each visible post goes to Jev with typed questions (11 categories, active hiring, recruiter, work mode, skills, engagement bait, professional value); the filter modes, collapse bar and caches are code. |
| Requirements | Node and pnpm, Edge or Chrome with developer mode, and a TypeSafe key (`TYPESAFE_MODEL=jev-latest`) in `backend/.env`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Job seekers who want LinkedIn's feed narrowed to openings, recruiters and useful posts instead of hidden entirely.
- Mismatch: anyone who can't run a local backend or send visible post text to TypeSafe; the UI and docs are in Spanish.

## How it works

`backend/src/services/jev.ts` uses the official `@typesafe-ai/sdk` client and calls `systemOne` with the post as state and parallel typed questions; the key stays in the backend and never ships in the extension. Integration evidence: [`backend/src/services/jev.ts`](https://github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/backend/src/services/jev.ts).

## Get started

Install dependencies, put your TypeSafe key in `backend/.env`, start the backend, build the extension and load `dist/` unpacked.

```sh
git clone https://github.com/lautigrz/clean-feed-linkedin
cd clean-feed-linkedin && pnpm install
cp backend/.env.example backend/.env  # add TYPESAFE_API_KEY
pnpm backend:dev & pnpm build  # then load dist/ unpacked
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (features, filter modes): [github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/README.md](https://github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/README.md)
- Screenshot: [github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/clean-feed.png](https://github.com/lautigrz/clean-feed-linkedin/blob/e1ebcd432d71131118d955b56602c5d077610f59/clean-feed.png)

## Limits and data handling

Visible post text and metadata are sent to TypeSafe from the local backend; results are cached in `chrome.storage.local` (up to 1,000 hashes for 7 days). LinkedIn page changes can break the DOM selectors. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit e1ebcd432d71](https://github.com/lautigrz/clean-feed-linkedin/tree/e1ebcd432d71131118d955b56602c5d077610f59). Inspected the README, the repository root (no licence file) and `backend/src/services/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
