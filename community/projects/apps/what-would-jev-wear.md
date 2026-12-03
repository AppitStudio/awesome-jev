# What Would Jev Wear? by arjunatharvagupta-sys (type the occasion and 2–5 outfits; Jev picks what to wear)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Mobile-first, fashion-editorial web app: describe the occasion (event, dress code, location, weather, vibe) and two to five outfits, and Jev picks the best one. A single call asks every question at once (the winner, 0–5 scores for occasion fit and dress code, 0–4 scores for weather and vibe, a mismatch flag and which item clashes), and the app composes the verdict in code with no generated prose.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/arjunatharvagupta-sys/what-would-jev-wear) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/arjunatharvagupta-sys/what-would-jev-wear#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); BYOK TypeSafe costs and your own hosting. No hosted public instance found. Checked 2026-12-03. |
| Jev evidence | [`src/lib/typesafe.ts`](https://github.com/arjunatharvagupta-sys/what-would-jev-wear/blob/eeab3fd64aa05c03e715b80e25cbe4fa7c4bb98a/src/lib/typesafe.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [arjunatharvagupta-sys](https://github.com/arjunatharvagupta-sys). Independently curated. |
| Format | Vite + TypeScript web app |
| Platform and availability | Web app (Vite + TypeScript) you build and host yourself behind a same-origin proxy (here.now, Netlify, Vercel or Cloudflare). |
| Jev's role | Chooses the winning outfit and scores each one for fit, dress code, weather and vibe, flagging the clashing item. |
| Requirements | Node.js; a TypeSafe API key; a host that proxies `/ask` to TypeSafe (TypeSafe blocks direct browser calls). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Anyone stuck choosing between outfits for an event, or a small worked example of composing many Jev questions in one call.
- Mismatch: style advice or outfit generation; it only ranks the outfits you type.

## How it works

`src/lib/typesafe.ts` sends one `POST /v1/systemone` per evaluation with a `choice` question over outfit IDs plus per-outfit `score`, `noul` and `choice` questions; `vite.config.ts`, `vercel.json` and `public/_redirects` map the relative route to `api.typesafe.ai`. Integration evidence: [`src/lib/typesafe.ts`](https://github.com/arjunatharvagupta-sys/what-would-jev-wear/blob/eeab3fd64aa05c03e715b80e25cbe4fa7c4bb98a/src/lib/typesafe.ts).

## Get started

Install, set your key and run the dev server.

```sh
git clone https://github.com/arjunatharvagupta-sys/what-would-jev-wear && cd what-would-jev-wear
npm install
cp .env.example .env   # set VITE_TYPESAFE_API_KEY
npm run dev            # http://localhost:5213
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How the decision works: [github.com/arjunatharvagupta-sys/what-would-jev-wear#how-the-decision-works](https://github.com/arjunatharvagupta-sys/what-would-jev-wear#how-the-decision-works)

## Limits and data handling

Occasion and outfit descriptions go to TypeSafe. In development the key is read in the browser build, so keep it to local use; for deployments put it in the host's proxy variables. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit eeab3fd64aa0](https://github.com/arjunatharvagupta-sys/what-would-jev-wear/tree/eeab3fd64aa05c03e715b80e25cbe4fa7c4bb98a). Inspected the README, licence status (no licence file) and `src/lib/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
