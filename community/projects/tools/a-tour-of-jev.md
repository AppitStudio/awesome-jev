# A Tour of Jev by Ryudai Kimura (hands-on, A Tour of Go-style local tutorial for Jev in English and Japanese)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Unofficial local tutorial in the style of A Tour of Go: read a lesson on the left, edit and run code on the right, and see Jev's answer as a probability readout (a scale for Noul, bars for Choice, a ruler for Score). Lessons are based on the TypeSafe docs and available in English and Japanese, including lessons that compare or combine Jev with small LLMs. Calls go through a local server that keeps your keys out of the browser, either straight to TypeSafe or through Vercel AI Gateway.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bigdra50/a-tour-of-jev) |
| Maintainer | [Ryudai Kimura (bigdra50)](https://github.com/bigdra50). Independently curated. |
| Format | Bun/TypeScript local web app (or Docker) |
| Requirements | Bun 1.3+; a TypeSafe API key or a Vercel AI Gateway key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/server/providers/typesafe.ts`](https://github.com/bigdra50/a-tour-of-jev/blob/ec25f0a5c01f9ddf7bd6122c386be59e073bed3a/src/server/providers/typesafe.ts) at the pinned commit. |

## When to use

- Developers learning Noul, Choice and Score by running and editing examples.
- Mismatch: official TypeSafe documentation; this is an independent tutorial.

## How it works

`src/server/providers/typesafe.ts` forwards each lesson's request to `https://api.typesafe.ai/v1/systemone`; a Route menu switches to Vercel AI Gateway. Integration evidence: [`src/server/providers/typesafe.ts`](https://github.com/bigdra50/a-tour-of-jev/blob/ec25f0a5c01f9ddf7bd6122c386be59e073bed3a/src/server/providers/typesafe.ts).

## Get started

Clone, add a key and start the local server.

```sh
git clone https://github.com/bigdra50/a-tour-of-jev.git && cd a-tour-of-jev
bun install
cp .env.example .env.local   # TYPESAFE_API_KEY or AI_GATEWAY_API_KEY
bun run dev                  # http://localhost:8765
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/bigdra50/a-tour-of-jev#readme](https://github.com/bigdra50/a-tour-of-jev#readme)

## Limits and data handling

Lesson inputs go to TypeSafe or Vercel AI Gateway. Hosted mode has no authentication of its own, so anyone who reaches it can spend your keys. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit ec25f0a5c01f](https://github.com/bigdra50/a-tour-of-jev/tree/ec25f0a5c01f9ddf7bd6122c386be59e073bed3a). Inspected the README, licence status (no licence file) and `src/server/providers/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
