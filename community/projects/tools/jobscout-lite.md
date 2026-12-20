# jobscout-lite

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

On-demand job search CLI that fetches public ATS feeds, filters them, then scores survivors against your profile with Jev under a daily dollar cap.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HarshitJ1207/jobscout-lite) |
| Maintainer | [HarshitJ1207](https://github.com/HarshitJ1207). Independently curated. |
| Format | Node.js CLI and Claude Code skills (no license file) |
| Requirements | Node.js and `TYPESAFE_API_KEY` in `.env`. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.js`](https://github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/src/jev.js) at the pinned commit. |

## When to use

- You want fresh job postings scored for fit against your profile only when you run it.
- You want a Jev scoring loop with a hard daily spending cap.

## How it works

Fetches postings from public ATS feeds, applies filters, and scores new postings with Jev (`src/jev.js`, `src/score.js`); later runs score only new postings. Integration evidence: [`src/jev.js`](https://github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/src/jev.js).

## Get started

Install dependencies, put `TYPESAFE_API_KEY` in `.env`, and run the CLI or the setup skill.

```sh
git clone https://github.com/HarshitJ1207/jobscout-lite.git
cd jobscout-lite
npm install
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/src/jev.js](https://github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/src/jev.js)
- Project README: [github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/README.md](https://github.com/HarshitJ1207/jobscout-lite/blob/227851c0dbbff84859697a9fbfbfea20295f5b12/README.md)

## Limits and data handling

No license file, so no open-source license is granted. README estimates about $0.0001 per job scored; a first run is a few cents. Profile and job text go to TypeSafe.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 227851c0dbbf](https://github.com/HarshitJ1207/jobscout-lite/tree/227851c0dbbff84859697a9fbfbfea20295f5b12). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
