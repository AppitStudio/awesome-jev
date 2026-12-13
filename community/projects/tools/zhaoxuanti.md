# Zhaoxuanti by lihuithe (Zhihu feed collector plus a local Jev workbench that scores video topic ideas)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Two parts: a Chrome extension that collects titles, links and engagement counts from your Zhihu home feed (with auto-scroll) and exports CSV, and a local Node.js workbench that sends the CSV to Jev in batches. For each title Jev answers whether it fits your chosen topic types and scores its value for an in-depth video on a five-level rubric; you can then export the worthwhile rows. Chinese UI.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lihuithe/zhaoxuanti) |
| Maintainer | [lihuithe](https://github.com/lihuithe). Independently curated. |
| Format | Chrome extension + local Node.js web app |
| Requirements | Chrome, Node.js 22+, and a TypeSafe API key for the analysis step (the extension and CSV preview work without one). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`analyzer/jev.js`](https://github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/jev.js) at the pinned commit. |

## When to use

- Zhihu-focused creators who want a first-pass ranking of feed topics for video ideas, with typed fit and value scores instead of reading every post.
- Mismatch: other platforms, or teams that need audited audience data; scores are a model judgement on titles and engagement counts only.

## How it works

`analyzer/jev.js` builds one `choice` question per title and topic type plus a five-level `score` question, with the title and engagement percentiles in the state, and posts batches of up to 10 rows (at most 60 questions, 3 in parallel) to `api.typesafe.ai/v1/systemone`. `analyzer/server.js` serves the workbench on `127.0.0.1:3876`. Integration evidence: [`analyzer/jev.js`](https://github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/jev.js).

## Get started

Load the extension unpacked to collect a CSV, then run the local workbench and add your key under model settings.

```sh
git clone https://github.com/lihuithe/zhaoxuanti.git && cd zhaoxuanti
npm ci && npm start   # http://127.0.0.1:3876/
# Chrome: chrome://extensions → Load unpacked → extension/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev question builder: [github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/jev.js](https://github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/jev.js)
- Chrome extension: [github.com/lihuithe/zhaoxuanti/tree/32bff0d82421e1c6d324a05c0513024194532aa9/extension](https://github.com/lihuithe/zhaoxuanti/tree/32bff0d82421e1c6d324a05c0513024194532aa9/extension)
- Sample CSV: [github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/示例.csv](https://github.com/lihuithe/zhaoxuanti/blob/32bff0d82421e1c6d324a05c0513024194532aa9/analyzer/示例.csv)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Titles and engagement counts go to TypeSafe; the key is stored in plain text in the project's `.env`. The extension scrapes your own Zhihu feed; check Zhihu's terms before bulk collection. Created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 32bff0d82421](https://github.com/lihuithe/zhaoxuanti/tree/32bff0d82421e1c6d324a05c0513024194532aa9). Inspected the README, the repository root (no licence file) and `analyzer/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
