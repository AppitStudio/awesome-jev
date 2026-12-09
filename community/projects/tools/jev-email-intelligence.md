# jev-email-intelligence by Nick Munene (a small TypeScript client that asks Jev for an email's category, relevance score and spam probability)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A compact TypeScript example of an email classifier on Jev. One request asks three typed questions about an email: a Choice over nine categories (spam, newsletter, promotion, account, security, transactional, personal, social, other), a five-level relevance Score and a yes/no spam Noul. Config and responses are validated with Zod. The demo classifies one sample email.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/NickM101/jev-email-intelligence) |
| Maintainer | [Nick Munene](https://github.com/NickM101). Independently curated. |
| Format | TypeScript example (Node.js, pnpm) |
| Requirements | Node.js with pnpm, and a TypeSafe key (`TYPESAFE_API_KEY`; `JEV_MODEL` defaults to `jev-latest`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/client.ts`](https://github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/jev/client.ts) at the pinned commit. |

## When to use

- A starting point for typed email classification with Choice, Score and Noul in one request.
- Mismatch: a mail client or filter; nothing connects to a mailbox.

## How it works

`src/jev/client.ts` posts the email state and the questions from `src/jev/schemas.ts` to `https://api.typesafe.ai/v1/systemone` and parses the answers with a Zod schema. Integration evidence: [`src/jev/client.ts`](https://github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/jev/client.ts).

## Get started

Install dependencies, add your key to `.env` and run the sample.

```sh
git clone https://github.com/NickM101/jev-email-intelligence
cd jev-email-intelligence && pnpm install
echo 'TYPESAFE_API_KEY=...' > .env
pnpm dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Question definitions: [github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/jev/schemas.ts](https://github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/jev/schemas.ts)
- Demo entry point: [github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/index.ts](https://github.com/NickM101/jev-email-intelligence/blob/5bc7ab9f82892430d405fe8381c4c90d89f7bc35/src/index.ts)

## Limits and data handling

Email content is sent to TypeSafe. The repository is a minimal demo with one sample email and no tests or accuracy figures. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 5bc7ab9f8289](https://github.com/NickM101/jev-email-intelligence/tree/5bc7ab9f82892430d405fe8381c4c90d89f7bc35). Inspected the README, the repository root (no licence file) and `src/jev/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
