# Going Rate by ahmardchain (a going-rate card for agent spending sessions; Jev decision steps classify the task and settle the payment)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Before you approve a Kite Passport spending session with your passkey, Going Rate tells you and the agent what people usually approve for that kind of task, so the agent asks for the right caps the first time. It runs as two OpenServ SERV Reasoning graphs: "Price the ask" (code validates the caps, a Jev decision step picks one of 8 task types, code computes p25 / median / p75 and suggested caps, a small model writes one sentence) and "Settle the payment" (code parses Kite's raw JSON, a Jev decision step decides paid / refused / pending / rejected, code checks listed versus charged price and whether the rate should learn, a model writes the ledger note). Built for SERV Hackathon 02 (Kite track); a public ledger lists real payments.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ahmardchain/going-rate) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://going-rate.ahmardchain.workers.dev/) |
| Pricing and access | Free live demo, no account needed. Running your own copy needs an OpenServ SERV API key (and Kite Passport for real payments); usage is billed to your accounts. Checked 2026-12-08. |
| Jev evidence | [`docs/graphs/README.md`](https://github.com/ahmardchain/going-rate/blob/1155503fadaa519e5bef83b651d6af6194e569e7/docs/graphs/README.md) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/Ahmardchain/status/2130259466369093989)). |
| Maintainer | [ahmardchain](https://github.com/ahmardchain) ([@Ahmardchain](https://x.com/Ahmardchain) on X). Independently curated. |
| Format | Cloudflare Worker web app + CLI (JavaScript) |
| Platform and availability | Hosted demo on Cloudflare Workers; source runs locally with Wrangler. |
| Jev's role | Makes the two structured decisions (task type; payment outcome) inside SERV graphs; all money maths is code. |
| Requirements | Node.js 22+, Wrangler, and an OpenServ `SERV_API_KEY`; Kite Passport (`kpass`) for real spending sessions. |
| License | [MIT](https://github.com/ahmardchain/going-rate/blob/1155503fadaa519e5bef83b651d6af6194e569e7/LICENSE) |

## When to use

- Builders of paying agents who want approval caps grounded in what similar tasks actually cost.
- Mismatch: anyone not using Kite Passport; and teams that need direct TypeSafe calls, since Jev runs inside OpenServ's graphs.

## How it works

Jev is reached indirectly: `src/core/graph.js` calls OpenServ's Responses API (`https://inference-api.openserv.ai/v1/responses`) with each graph's `gr_` id, and SERV runs the graph's decision steps on Jev; `docs/graphs/` holds the graph prompts and schemas. The repository makes no direct TypeSafe API call. Integration evidence: [`docs/graphs/README.md`](https://github.com/ahmardchain/going-rate/blob/1155503fadaa519e5bef83b651d6af6194e569e7/docs/graphs/README.md).

## Get started

Try the live demo, or run it locally with your SERV key.

```sh
git clone https://github.com/ahmardchain/going-rate && cd going-rate
npm install && npm test
SERV_API_KEY=... npm run dev   # http://localhost:8787
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [going-rate.ahmardchain.workers.dev/](https://going-rate.ahmardchain.workers.dev/)
- Payment ledger: [going-rate.ahmardchain.workers.dev/ledger](https://going-rate.ahmardchain.workers.dev/ledger)
- Write-up: [github.com/ahmardchain/going-rate/blob/1155503fadaa519e5bef83b651d6af6194e569e7/docs/MEDIUM-ARTICLE.md](https://github.com/ahmardchain/going-rate/blob/1155503fadaa519e5bef83b651d6af6194e569e7/docs/MEDIUM-ARTICLE.md)

## Limits and data handling

Task descriptions and Kite payment JSON go to OpenServ (and on to Jev and an LLM inside SERV graphs). Price data is the maintainer's own ledger of real payments. Hackathon project.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 1155503fadaa](https://github.com/ahmardchain/going-rate/tree/1155503fadaa519e5bef83b651d6af6194e569e7). Inspected the README, LICENSE, `src/core/graph.js` and `docs/graphs/README.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
