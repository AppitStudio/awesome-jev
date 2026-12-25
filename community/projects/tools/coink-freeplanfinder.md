# CoinK FreePlanFinder

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Local web app that searches for product free tiers, shows official-site evidence, and uses TypeSafe Jev to score each result against your needs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/coinksi/coink-freeplanfinder) |
| Maintainer | [coinksi](https://github.com/coinksi). Independently curated. |
| Format | Local Node.js server and web page (no LICENSE file) |
| Requirements | Node.js 22+; a Keenable API key for search and a TypeSafe Jev API key for scoring. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`search.mjs`](https://github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/search.mjs) at the pinned commit. |

## When to use

- You want to compare free plans or free quotas across products with sources.
- You want search results scored by a decision model rather than ranked by keywords.

## How it works

The local server searches and reads pages through Keenable, then asks TypeSafe Jev to score each result (`search.mjs` calls `https://api.typesafe.ai`). The page shows official evidence alongside community sources and Jev scores. Integration evidence: [`search.mjs`](https://github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/search.mjs).

## Get started

```sh
git clone https://github.com/coinksi/coink-freeplanfinder.git
cd coink-freeplanfinder
npm start   # open http://127.0.0.1:4173
```

Enter both keys in the page's API settings. Not run on the review host.

## Examples and demos

- Search and scoring: [github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/search.mjs](https://github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/search.mjs)
- Project README: [github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/README.md](https://github.com/coinksi/coink-freeplanfinder/blob/5679462b8f689b05c52ab73cb9abcaeb556efc7f/README.md)

## Limits and data handling

README is in Chinese. No LICENSE file, so reuse terms are unverified. Depends on the third-party Keenable search API.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 5679462b8f68](https://github.com/coinksi/coink-freeplanfinder/tree/5679462b8f689b05c52ab73cb9abcaeb556efc7f). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
