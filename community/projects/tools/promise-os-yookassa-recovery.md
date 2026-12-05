# PROMISE.OS by MikhailDM09 (a hackathon shop agent on YooKassa MCP where Jev works out why a sale was abandoned and code decides the new invoice)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A Russian-language Next.js service from the YooKassa MCP hackathon. Its main flow recovers unpaid orders: it finds cancelled or pending payments through YooKassa MCP, Jev reads the correspondence and payment history and answers why the buyer left, whether they still want to buy or asked not to be contacted, and how urgent it is; shop rules in code then decide whether to send a new invoice and with what discount. The README reports on 51 synthetic cases 82.4% reason accuracy at 0.2 s median, versus local LLMs at 4–13 s.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Feodod/promise-os) |
| Maintainer | [MikhailDM09 (Feodod)](https://github.com/Feodod). Independently curated. |
| Format | Next.js web app + TypeScript service |
| Requirements | Node.js; YooKassa MCP shop credentials; `JEV_API_URL` and `JEV_API_KEY` for Jev, or a local Ollama model as fallback. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/server/decisions/jev-engine.ts`](https://github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/src/lib/server/decisions/jev-engine.ts) at the pinned commit. |

## When to use

- Developers building commerce agents who want a model to read buyer intent while payments, discounts and refunds stay under code rules and staff approval.
- Mismatch: non-Russian shops or payment providers other than YooKassa without adaptation; the UI and docs are in Russian.

## How it works

`src/lib/server/decisions/jev-engine.ts` posts Choice, Noul and Score questions to TypeSafe's `/v1/systemone` (`jev-latest`) and records which model answered; `planRecovery` applies the shop's rules, and the model never sets amounts, discounts or payment status. Integration evidence: [`src/lib/server/decisions/jev-engine.ts`](https://github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/src/lib/server/decisions/jev-engine.ts).

## Get started

Install, copy the environment template and run the dev server.

```sh
git clone https://github.com/Feodod/promise-os && cd promise-os
npm install
cp .env.example .env   # YooKassa MCP + JEV_API_URL/JEV_API_KEY
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Recovery evaluation: [github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/docs/EVAL_RECOVERY.md](https://github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/docs/EVAL_RECOVERY.md)
- Architecture: [github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/docs/ARCHITECTURE.md](https://github.com/Feodod/promise-os/blob/cd388daa87dbb6c76196bfe0d25b26f40acef222/docs/ARCHITECTURE.md)

## Limits and data handling

Buyer correspondence and payment history are sent to TypeSafe when Jev is enabled; check your privacy obligations before using real customer data. Evaluation uses synthetic test data. Hackathon project, first published 2026-12-05. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit cd388daa87db](https://github.com/Feodod/promise-os/tree/cd388daa87dbb6c76196bfe0d25b26f40acef222). Inspected the README, licence status (no licence file) and `src/lib/server/decisions/jev-engine.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
