# Phone Review Ratings (jev-feedback-classifier)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

TypeScript script that turns free-text phone reviews into 1-5 star ratings per topic (camera, battery, display and others) with TypeSafe Jev, keeping a rating only when Jev judges the topic mentioned.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vishaljain987/jev-feedback-classifier) |
| Maintainer | [vishaljain987](https://github.com/vishaljain987). Independently curated. |
| Format | TypeScript script for Node.js / GitHub Codespaces |
| Requirements | Node.js; a TYPESAFE_API_KEY; reviews in data/phone_reviews.csv. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/rate-reviews.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/rate-reviews.ts), [src/topics.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/topics.ts) at the pinned commit. |

## When to use

- You want per-topic satisfaction ratings from product reviews without writing a rubric prompt.
- You want a small example that pairs a mention check with a score question.

## How it works

For each review and topic, Jev answers whether the topic is mentioned and how satisfied the reviewer is; a rating is kept only if the mention probability is at least 0.5, and topic averages cover only mentioning reviews. Integration evidence: [src/rate-reviews.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/rate-reviews.ts), [src/topics.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/topics.ts) at the pinned commit.

## Get started

```sh
npm install
npm start
```

The README describes setup in GitHub Codespaces with the key as a Codespaces secret. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/README.md)
- Jev integration: [src/rate-reviews.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/rate-reviews.ts)
- Jev integration: [src/topics.ts](https://github.com/vishaljain987/jev-feedback-classifier/blob/941d1ec1bface2ad189e655e6def83c43ff17686/src/topics.ts)

## Limits and data handling

No LICENSE file at the reviewed commit, so reuse terms are unverified. Review text is sent to TypeSafe, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 941d1ec1bfac](https://github.com/vishaljain987/jev-feedback-classifier/tree/941d1ec1bface2ad189e655e6def83c43ff17686). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
