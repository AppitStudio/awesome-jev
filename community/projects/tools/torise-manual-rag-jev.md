# 家電取扱説明書 RAG × Jev by yawaraka (appliance-manual RAG chatbot that uses Jev as gates before and after retrieval so not every question reaches the LLM)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

RAG chatbot over the manuals of three made-up appliances (air conditioner, microwave, washing machine). Before retrieval, one Jev Choice question sorts the question into safety emergency, in scope or out of scope (safety wins when its probability passes a threshold, not only when it is top); after vector search, a Noul question per chunk asks whether that excerpt alone answers it. Only kept chunks go to Gemini, and with none the bot says the manual does not cover it without calling the LLM. A comparison mode runs plain RAG side by side with per-step timings. Jev timeouts (1.5 s) fall back to plain RAG; a mock gate runs without a key. Japanese UI and README.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/satoshi3128/torise) |
| Maintainer | [yawaraka (satoshi3128)](https://github.com/satoshi3128). Independently curated. |
| Format | TypeScript (Next.js on Cloudflare Workers, Supabase pgvector) |
| Requirements | Node.js and pnpm; Supabase/Postgres with pgvector, Gemini and TypeSafe API keys, Cloudflare for deployment. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/rag/gates/jev.ts`](https://github.com/satoshi3128/torise/blob/a8097b562ebd129b0fdccdeb817a28c82c4f86bb/src/rag/gates/jev.ts) at the pinned commit. |

## When to use

- Builders of support or manual chatbots who want to skip LLM calls for out-of-scope or unanswerable questions.
- Mismatch: a drop-in product; it is a demo on fictional manuals.

## How it works

`src/rag/gates/jev.ts` asks the pre-gate Choice and per-chunk Noul questions with `TypeSafeClient` from `@typesafe-ai/sdk`; the pipeline only depends on a `DecisionGate` interface, so Jev and the mock are swappable. Integration evidence: [`src/rag/gates/jev.ts`](https://github.com/satoshi3128/torise/blob/a8097b562ebd129b0fdccdeb817a28c82c4f86bb/src/rag/gates/jev.ts).

## Get started

Install, fill in the environment variables, then run the dev server.

```sh
git clone https://github.com/satoshi3128/torise && cd torise
pnpm install
cp .env.example .env.local   # Gemini, Supabase, TypeSafe keys
pnpm dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [torise-production.satoshi-sync-biz.workers.dev](https://torise-production.satoshi-sync-biz.workers.dev)

## Limits and data handling

Questions and retrieved chunks are sent to TypeSafe and Gemini. Demo data only. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit a8097b562ebd](https://github.com/satoshi3128/torise/tree/a8097b562ebd129b0fdccdeb817a28c82c4f86bb). Inspected the README, licence status (no licence file) and `src/rag/gates/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
