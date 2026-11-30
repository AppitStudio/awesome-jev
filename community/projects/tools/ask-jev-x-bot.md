# Ask Jev (X bot) by Eirik Bjørndal (mention the bot under a thread; an LLM writes a typed question and Jev answers it with probabilities, no output LLM)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental X bot on a Cloudflare Worker. When someone mentions it, it collects the direct chain of posts above the mention, a GPT-5.6 Luna call turns that into a typed question, Jev evaluates it, and the bot replies with the options and probabilities rather than generated prose. It includes D1 storage with a spending ledger, a durable queue, signed X webhooks and a fixture suite; a deterministic preview runs locally with simulated providers. The example config disables processing and posting, and you configure your own bot account. Not the same project as the listed hrubymar10/ask-jev CLI.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/201549BL/ask-jev) |
| Maintainer | [Eirik Bjørndal](https://github.com/201549BL). Independently curated. |
| Format | TypeScript Cloudflare Worker (D1, queues) |
| Requirements | Node.js 24+, a Cloudflare account with Workers AI, an X developer app and bot account, and an OpenAI key for question preparation. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/gateway.ts`](https://github.com/201549BL/ask-jev/blob/38df43b7c68f73fe4b072cba4a16bea2311d1e7a/src/providers/gateway.ts) at the pinned commit. |

## When to use

- Developers who want a worked example of a social bot that answers with Jev probabilities instead of LLM text.
- Mismatch: a ready hosted bot; you deploy and run your own account.

## How it works

`src/providers/gateway.ts` runs the `typesafe/jev` model through the Workers AI binding with the prepared `state` and `questions`; `src/config.ts` pins the model id. Integration evidence: [`src/providers/gateway.ts`](https://github.com/201549BL/ask-jev/blob/38df43b7c68f73fe4b072cba4a16bea2311d1e7a/src/providers/gateway.ts).

## Get started

Copy the example configs and run the deterministic preview, which makes no X or model requests.

```sh
git clone https://github.com/201549BL/ask-jev && cd ask-jev
cp wrangler.example.jsonc wrangler.jsonc && cp .dev.vars.example .dev.vars
npm ci
npm run preview
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Fixture of a live Cloudflare Jev response: [github.com/201549BL/ask-jev/blob/main/tests/fixtures/cloudflare-jev.json](https://github.com/201549BL/ask-jev/blob/main/tests/fixtures/cloudflare-jev.json)

## Limits and data handling

Posts in the thread are sent to the question-preparation LLM and to Jev through Cloudflare. Early single-commit project. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 38df43b7c68f](https://github.com/201549BL/ask-jev/tree/38df43b7c68f73fe4b072cba4a16bea2311d1e7a). Inspected the README, licence status (no licence file) and `src/providers/gateway.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
