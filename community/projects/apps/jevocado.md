# Jevocado by arjunatharvagupta-sys (paste a conversation and your candidate replies; Jev picks the one that fits your intended tone)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Static Next.js web app for the "how do I say this" moment: paste the message you are replying to, describe the tone you want (warm but not eager, firm without being rude, short) and write two or more candidate replies. One Jev call scores every candidate against your intent, flags any that misread the tone and commits to a winner, with why it won and what the others got wrong. Jev never writes the message, so the words stay yours.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/arjunatharvagupta-sys/jevocado) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/arjunatharvagupta-sys/jevocado#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); BYOK TypeSafe costs and your own hosting. No hosted public instance found. Checked 2026-12-03. |
| Jev evidence | [`src/lib/jev/evaluation.ts`](https://github.com/arjunatharvagupta-sys/jevocado/blob/65b3551eb5411b34593f55c0a0ee37ad8a8d9c01/src/lib/jev/evaluation.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [arjunatharvagupta-sys](https://github.com/arjunatharvagupta-sys). Independently curated. |
| Format | Next.js static web app |
| Platform and availability | Static web app you build and host yourself (the README targets here.now, whose proxy adds the key server-side). |
| Jev's role | Picks the best-fitting reply, scores each candidate against your stated intent and flags tone misreads. |
| Requirements | Node.js; a TypeSafe API key; a host with a same-origin proxy that adds the key (here.now in the README, or the bundled dev proxy locally). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who draft several versions of a tricky text and want a second opinion on which lands right.
- Mismatch: if you want replies written for you; Jevocado only chooses between yours.

## How it works

`src/lib/jev/evaluation.ts` builds the questions (a choice over candidates plus per-candidate fit scores and tone flags) and sends them in one `POST /v1/systemone` through the relative `/ask` route; `scripts/dev-proxy.mjs` forwards that route with your key in development. Integration evidence: [`src/lib/jev/evaluation.ts`](https://github.com/arjunatharvagupta-sys/jevocado/blob/65b3551eb5411b34593f55c0a0ee37ad8a8d9c01/src/lib/jev/evaluation.ts).

## Get started

Install, add your key and run the dev server with its local proxy.

```sh
git clone https://github.com/arjunatharvagupta-sys/jevocado && cd jevocado
npm install
cp .env.example .env.local   # set TYPESAFE_API_KEY
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works and deployment notes: [github.com/arjunatharvagupta-sys/jevocado#readme](https://github.com/arjunatharvagupta-sys/jevocado#readme)

## Limits and data handling

The conversation, your intent and your candidate replies go to TypeSafe through your proxy. A public deployment lets anyone spend your TypeSafe credits unless you restrict access. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 65b3551eb541](https://github.com/arjunatharvagupta-sys/jevocado/tree/65b3551eb5411b34593f55c0a0ee37ad8a8d9c01). Inspected the README, licence status (no licence file) and `src/lib/jev/evaluation.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
