# Antibait by mormonnegro (a Chrome and Brave extension that hides ragebait in your X feed, with Jev judging each post's tone and a local filter that learns from your marks)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Spanish-language Manifest V3 extension for x.com. Each tweet is briefly blurred while Jev answers four yes/no questions about it (does it seek anger, insult or belittle, argue in bad faith, bait engagement), plus an optional question with your own definition. Local multilingual embeddings remember the posts you mark 🚫 or 👍, and a small logistic regression blends Jev's answers with your marks, giving your judgment up to 85% of the weight over time. Posts above the threshold collapse with the reason, or vanish entirely, and near-duplicates are caught too; a dashboard shows what was hidden.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mormonnegro/antibait) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/mormonnegro/antibait#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe key; usage is billed to your account. The local embedding model (~118 MB) downloads once. Checked 2026-12-08. |
| Jev evidence | [`src/lib/jev.js`](https://github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/src/lib/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [mormonnegro](https://github.com/mormonnegro). Independently curated. |
| Format | Browser extension (JavaScript, Manifest V3) |
| Platform and availability | Chrome or Brave (unpacked extension built from source), on x.com. |
| Jev's role | Answers four or five typed yes/no questions about each tweet's tone; the extension combines the probabilities with your personal filter. |
| Requirements | Node.js to build, Chrome or Brave in developer mode, and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Spanish-speaking X users who want ragebait filtered by a model plus their own feedback.
- Mismatch: other sites, or anyone who doesn't want tweet text sent to an API.

## How it works

`src/lib/jev.js` builds a System One request with the tweet as state and the tone questions, posting to `https://api.typesafe.ai/v1/systemone` with `jev-latest`; `src/lib/scorer.js` combines the answers with the local embedding filter. Integration evidence: [`src/lib/jev.js`](https://github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/src/lib/jev.js).

## Get started

Build the extension, load `dist/` unpacked, paste your TypeSafe key in settings and download the local model.

```sh
git clone https://github.com/mormonnegro/antibait.git && cd antibait
npm install
npm run build
# chrome://extensions -> Developer mode -> Load unpacked -> dist/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev client: [github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/src/lib/jev.js](https://github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/src/lib/jev.js)
- Live check script: [github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/scripts/probar-jev.mjs](https://github.com/mormonnegro/antibait/blob/5887df2df394b1329735b03262197229b86743ef/scripts/probar-jev.mjs)

## Limits and data handling

Text of the tweets you scroll past goes to TypeSafe, so usage grows with how much you read. Interface and docs are in Spanish. No licence file, so reuse rights are not granted. Using an extension to modify x.com is subject to X's terms.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 5887df2df394](https://github.com/mormonnegro/antibait/tree/5887df2df394b1329735b03262197229b86743ef). Inspected the README, the repository root (no licence file) and `src/lib/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
