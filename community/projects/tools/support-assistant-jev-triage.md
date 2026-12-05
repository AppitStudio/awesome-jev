# Customer Support AI Assistant by Sairaj (a support chat app where Jev triages each message by department, urgency and escalation before RAG answers it)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A Next.js and Supabase support assistant built as a technical challenge. Jev, called through OpenRouter's Decisions API, classifies each incoming message by department, rates urgency on a 1–5 rubric and gives an escalation probability; answers come from a pgvector knowledge base built from uploaded documents, and escalations go to an n8n webhook.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sairaj237/Customer-Support-AI-Assistant) |
| Maintainer | [Sairaj (sairaj237)](https://github.com/sairaj237). Independently curated. |
| Format | Next.js app + Supabase edge functions + n8n workflow |
| Requirements | Node.js, a Supabase project (Postgres + pgvector, Storage, Edge Functions), an OpenRouter key; optional n8n. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/classifier.ts`](https://github.com/sairaj237/Customer-Support-AI-Assistant/blob/db74cb9066505d72fbd46e8c07513d481ef5f031/src/lib/classifier.ts) at the pinned commit. |

## When to use

- Developers looking for a compact example of Jev as the triage step in a RAG support bot with human escalation.
- Mismatch: a production help desk; it is a challenge project with no stated maintenance.

## How it works

`src/lib/classifier.ts` sends one Choice (department), one Score (urgency) and one Noul (escalate) question for `~typesafe/jev-latest` to OpenRouter's Decisions API and maps the answers; an OpenRouter chat model writes the reply from the retrieved chunks. Integration evidence: [`src/lib/classifier.ts`](https://github.com/sairaj237/Customer-Support-AI-Assistant/blob/db74cb9066505d72fbd46e8c07513d481ef5f031/src/lib/classifier.ts).

## Get started

Set up Supabase (schema and edge functions), add the keys, then run the app.

```sh
git clone https://github.com/sairaj237/Customer-Support-AI-Assistant && cd Customer-Support-AI-Assistant
npx supabase link --project-ref <your-project-ref>
npx supabase functions deploy process-document
npx supabase functions deploy retrieve
npm install && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- n8n escalation workflow: [github.com/sairaj237/Customer-Support-AI-Assistant/blob/db74cb9066505d72fbd46e8c07513d481ef5f031/n8n-escalation-workflow.json](https://github.com/sairaj237/Customer-Support-AI-Assistant/blob/db74cb9066505d72fbd46e8c07513d481ef5f031/n8n-escalation-workflow.json)

## Limits and data handling

Customer messages go to OpenRouter (Jev and the chat model). Technical-challenge project, first published 2026-12-05. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit db74cb906650](https://github.com/sairaj237/Customer-Support-AI-Assistant/tree/db74cb9066505d72fbd46e8c07513d481ef5f031). Inspected the README, licence status (no licence file) and `src/lib/classifier.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
