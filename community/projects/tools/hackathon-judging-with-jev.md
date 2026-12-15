# Judging a hackathon with Jev by jlooper (score submitted GitHub repos against your rubric and get a ranked dashboard)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Give it a CSV of hackathon submissions. It shallow-clones each public repo (git hooks off, nothing executed), has Jev score the code and description against a weighted rubric in `config.json`, optionally counts sponsor-API usage as evidence, and writes one self-contained ranked `dashboard.html`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jlooper/hackathon-judging-with-jev) |
| Maintainer | [jlooper](https://github.com/jlooper) (Jen Looper). Independently curated. |
| Format | Node.js scripts (three steps: states, score, dashboard) |
| Requirements | Node.js 20.12+, `git`, public GitHub repos, and `TYPESAFE_API_KEY`. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`2-score.mjs`](https://github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/2-score.mjs) at the pinned commit. |

## When to use

- Hackathon organisers who want a first-pass ranking of many repos against their own criteria before human judging.
- Mismatch: judging UX or live demos; Jev reads code and descriptions only, and the README calls score gaps under about 0.15 ties.

## How it works

`2-score.mjs` sends each project's file tree, README and optional sponsor evidence to Jev with the official `@typesafe-ai/sdk` client, one Score question per rubric item with 5 levels, and stores the probabilities in `scores.json` for the dashboard. Integration evidence: [`2-score.mjs`](https://github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/2-score.mjs).

## Get started

Install, list submissions in `projects.csv`, set the rubric in `config.json`, add your key and run all three steps.

```sh
git clone https://github.com/jlooper/hackathon-judging-with-jev && cd hackathon-judging-with-jev
npm install
cp .env.example .env   # add TYPESAFE_API_KEY
npm run all            # then open dashboard.html
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Rubric file: [github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/config.json](https://github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/config.json)
- Sponsor evidence: [github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/evidence.mjs](https://github.com/jlooper/hackathon-judging-with-jev/blob/68f9b77f44dc81c4e748a41ba983076164bb5cf2/evidence.mjs)

## Limits and data handling

Each project's file tree, README and matched code snippets go to TypeSafe. Private repos are listed as not scored. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 68f9b77f44dc](https://github.com/jlooper/hackathon-judging-with-jev/tree/68f9b77f44dc81c4e748a41ba983076164bb5cf2). Inspected the README, repository root (no LICENSE file) and `2-score.mjs` at the pinned commit; nothing was run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
