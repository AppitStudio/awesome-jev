# jev-recommender by rohittiwari-dev (a "what should I learn next?" recommender where plain code shortlists and Jev judges each tutorial)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small TypeScript reference service: plain code builds a shortlist of 12 unseen tutorials, Jev answers two questions per item in one batched request (Noul: would the learner pick this next; Score: how well does the level fit), and plain code applies thresholds, weights and fallbacks. Failures degrade to the shortlist order, labelled `popular`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rohittiwari-dev/jev-recommender) |
| Maintainer | [rohittiwari-dev](https://github.com/rohittiwari-dev). Independently curated. |
| Format | TypeScript Node.js demo service |
| Requirements | Node.js 22+ and a TypeSafe API key (`@typesafe-ai/sdk` 0.7.0); an offline word-overlap stub runs without a key. |
| License | No licence file (README and package.json say MIT) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/jev.ts) at the pinned commit. |

## When to use

- A compact, readable pattern for re-ranking a shortlist with typed probabilities and code-owned thresholds.
- Mismatch: a production recommender; the catalogue is a fixed sample and the thresholds are the author's starting values.

## How it works

`src/jev.ts` sends the learner (goal, finished, liked, dropped) as `state` with `wants_<id>` Noul and `level_<id>` Score questions for every shortlisted item in parallel; `src/recommend.ts` keeps items with `wants >= 0.6`, ranks them and fills from the shortlist. Retries and a 4-second budget come from the SDK settings; 4xx errors are thrown, not hidden. Integration evidence: [`src/jev.ts`](https://github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/jev.ts).

## Get started

Install, export your key and run the demo (or the offline stub).

```sh
git clone https://github.com/rohittiwari-dev/jev-recommender.git && cd jev-recommender
npm install
export TYPESAFE_API_KEY=<your-api-key>
npm run demo
npm run demo:offline   # word overlap, not Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Pipeline and thresholds: [github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/recommend.ts](https://github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/recommend.ts)
- Offline stub: [github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/offline.ts](https://github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/src/offline.ts)
- Tests: [github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/test/recommend.test.ts](https://github.com/rohittiwari-dev/jev-recommender/blob/68b31cbb0c621c56e840bd24f0c61436e83ee21c/test/recommend.test.ts)

## Limits and data handling

No LICENSE file on the reviewed commit; the README and package.json say MIT, but no licence text is included. Learner history and tutorial descriptions go to TypeSafe. The tests check the pipeline against a fake API, not Jev's answer quality.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 68b31cbb0c62](https://github.com/rohittiwari-dev/jev-recommender/tree/68b31cbb0c621c56e840bd24f0c61436e83ee21c). Inspected the README, the repository root (no licence file) and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
