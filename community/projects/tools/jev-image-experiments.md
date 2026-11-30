# jev-image by Tatsuya Yamamoto (experiment monorepo for Jev's image input: a camera app asks preset yes/no questions about each frame)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small Vite monorepo of browser experiments with Jev's image support. The first app sends camera frames to Jev with preset Noul questions (is someone raising a hand, is something left in the aisle) and shows the probability. The README records practical API notes: TypeSafe rejects browser CORS from localhost, so calls go through the Vite dev proxy, which also adds the key and the images opt-in header; only PNG/JPEG between 280 and 1568 px per side are accepted. Japanese README.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yamatatsu/jev-image) |
| Maintainer | [Tatsuya Yamamoto](https://github.com/yamatatsu). Independently curated. |
| Format | TypeScript (Vite+, pnpm) browser experiments |
| Requirements | Node.js 26, pnpm and Vite+ (`vp`); a TypeSafe API key with image access. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`apps/01-hand-raise/vite.config.ts`](https://github.com/yamatatsu/jev-image/blob/942e5abe8dd9b05b09436e6797a912fe41c7edfa/apps/01-hand-raise/vite.config.ts) at the pinned commit. |

## When to use

- Developers trying Jev's image questions on live camera frames before building a real feature.
- Mismatch: production use; it only runs on the dev/preview server.

## How it works

`apps/01-hand-raise/vite.config.ts` proxies `/api/jev` to `https://api.typesafe.ai/v1`, adding the API key and the `typesafe-danger-zone-images` header server-side; `src/lib/jev.ts` builds the Noul questions. Integration evidence: [`apps/01-hand-raise/vite.config.ts`](https://github.com/yamatatsu/jev-image/blob/942e5abe8dd9b05b09436e6797a912fe41c7edfa/apps/01-hand-raise/vite.config.ts).

## Get started

Install, set your key, then start the first experiment.

```sh
git clone https://github.com/yamatatsu/jev-image && cd jev-image
vp install
export TYPESAFE_API_KEY=...
vp run dev:01
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hand-raise app: [github.com/yamatatsu/jev-image/tree/main/apps/01-hand-raise](https://github.com/yamatatsu/jev-image/tree/main/apps/01-hand-raise)

## Limits and data handling

Camera frames are sent to TypeSafe. Early experiments (one app so far). No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 942e5abe8dd9](https://github.com/yamatatsu/jev-image/tree/942e5abe8dd9b05b09436e6797a912fe41c7edfa). Inspected the README, licence status (no licence file) and `apps/01-hand-raise/vite.config.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
