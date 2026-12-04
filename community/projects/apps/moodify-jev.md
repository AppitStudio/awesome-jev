# JEV explainer + Moodify 2.0 by Shrish (a Jev explainer blog and a BERT-vs-Jev sentiment comparison app)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Two Next.js projects in one repo: a static explainer blog about Jev with simulated demos, and Moodify 2.0, which runs the same text through the original Moodify BERT sentiment model and through Jev and shows the results side by side, with a three-tries-per-visitor daily quota.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Shrishkd/JEV-MODEL) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Shrishkd/JEV-MODEL#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); Jev calls use your own TypeSafe or Vercel AI Gateway key. Checked 2026-12-05. |
| Jev evidence | [`app/src/lib/jev/provider.ts`](https://github.com/Shrishkd/JEV-MODEL/blob/ad152c4f548ae497720aa95a5ca4350c67063fbc/app/src/lib/jev/provider.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Shrish (Shrishkd)](https://github.com/Shrishkd). Independently curated. |
| Format | Next.js apps + FastAPI service |
| Platform and availability | Two Next.js web apps (Vercel-ready) plus an optional FastAPI BERT service; build from source. |
| Jev's role | Classifies sentiment on the compare page so it can be set against the BERT model's answer. |
| Requirements | Node.js; Python for the local BERT service; a TypeSafe key or Vercel AI Gateway key for live Jev (otherwise a mock). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Learners comparing a classic fine-tuned classifier with Jev on the same input.
- Mismatch: a production sentiment API.

## How it works

`app/src/lib/jev/provider.ts` speaks the native `/v1/systemone` shape to TypeSafe directly or through Vercel AI Gateway (`JEV_PROVIDER=auto` falls back to a mock without keys). Integration evidence: [`app/src/lib/jev/provider.ts`](https://github.com/Shrishkd/JEV-MODEL/blob/ad152c4f548ae497720aa95a5ca4350c67063fbc/app/src/lib/jev/provider.ts).

## Get started

Run the BERT service, the blog and the app locally.

```sh
git clone https://github.com/Shrishkd/JEV-MODEL && cd JEV-MODEL
cd bert-service && pip install -r requirements.txt && uvicorn main:app --port 8000
cd ../blog && npm install && npm run dev   # :3000
cd ../app && cp .env.example .env.local && npm install && npm run dev   # :3001
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Compare page source: [github.com/Shrishkd/JEV-MODEL/tree/ad152c4f548ae497720aa95a5ca4350c67063fbc/app/src/app/compare](https://github.com/Shrishkd/JEV-MODEL/tree/ad152c4f548ae497720aa95a5ca4350c67063fbc/app/src/app/compare)

## Limits and data handling

Text goes to TypeSafe or Vercel AI Gateway, and to Hugging Face in production BERT mode. The blog's demos are simulated. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit ad152c4f548a](https://github.com/Shrishkd/JEV-MODEL/tree/ad152c4f548ae497720aa95a5ca4350c67063fbc). Inspected the README, licence status (no licence file) and `app/src/lib/jev/provider.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
