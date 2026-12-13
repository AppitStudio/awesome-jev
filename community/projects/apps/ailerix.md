# Ailerix by tylerjharden (OpenAI-compatible model router where Jev classifies each request before a cost frontier picks the model)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A hosted model router with one public model slug, `ailerix/auto`. Jev sorts each request into one of seven task families (intelligence, coding, agents, vision, factual, long context, professional), then a cost-per-task walk along an Artificial Analysis snapshot picks the model. It offers OpenAI-style chat, a route endpoint that returns the decision, a System One-compatible endpoint, an OAuth MCP server, a playground and a Cursor plugin. Developer preview.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tylerjharden/ailerix) |
| Tags | `Source available` · `Pricing unverified` · `Commercial` |
| Product homepage | [Product homepage](https://ailerix.com) |
| Pricing and access | Anonymous callers get 25 routed requests per day (per the [docs](https://ailerix.com/docs)); routing, completions and credit purchases otherwise need a Clerk sign-in, and credits are prepaid through Stripe. No public price list was found (`/pricing` returned 404). The docs say completions stay mocked until provider credentials are added. Checked 2026-12-13. |
| Jev evidence | [`src/lib/system-one.ts`](https://github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/src/lib/system-one.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Commercial developer preview with prepaid credits; prices were not published at review time. No licence file. |
| Maintainer | [tylerjharden](https://github.com/tylerjharden). Independently curated. |
| Format | Hosted router + Next.js source (TypeScript) |
| Platform and availability | Web service and API (Next.js on Vercel, Neon Postgres); MCP server at `https://ailerix.com/api/mcp`; Hugging Face demo Space. |
| Jev's role | Classifier: Jev (`jev-latest`) answers typed task-family questions for each request; the router code then picks the cheapest model on the frontier for that family. Without a TypeSafe key, a local heuristic engine (`ailerix-local`) returns the same answer shapes. |
| Requirements | An Ailerix account or anonymous access for the hosted service; self-hosting needs a TypeSafe key, Clerk, Stripe, Neon Postgres and provider keys (see `docs/SETUP.md`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Developers evaluating classifier-first routing: send one model slug and let Jev's task-family call plus a cost frontier choose the model.
- Mismatch: production workloads that need published pricing, SLAs or a licence to self-host; this is a developer preview with no licence file and no public price list.

## How it works

`src/lib/system-one.ts` builds `/v1/systemone` requests to `api.typesafe.ai` with choice, score and noul questions over the prompt, and falls back to `evaluateLocal` when no key is configured. `src/lib/router.ts` turns the family answer into a cost-per-task pick along the frontier. Integration evidence: [`src/lib/system-one.ts`](https://github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/src/lib/system-one.ts).

## Get started

Try the hosted playground, or point an OpenAI-compatible client at Ailerix with `model: "ailerix/auto"`.

```sh
curl https://ailerix.com/api/v1/route \
  -H 'Content-Type: application/json' \
  -d '{"prompt": "Refactor this function to use async/await"}'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted docs: [ailerix.com/docs](https://ailerix.com/docs)
- Router: [github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/src/lib/router.ts](https://github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/src/lib/router.ts)
- Product spec: [github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/docs/SPEC.md](https://github.com/tylerjharden/ailerix/blob/41a3736eabf87d2ef324030b8b9874608f51ad94/docs/SPEC.md)
- Demo Space: [huggingface.co/spaces/tylerjharden/ailerix](https://huggingface.co/spaces/tylerjharden/ailerix)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default), so the source is readable but not open source. Prompts go to Ailerix and, for classification, to TypeSafe; routed completions go to the chosen provider. Routing quality depends on Jev's family call and on a dated Artificial Analysis snapshot. Pricing for credits was not published at review time.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 41a3736eabf8](https://github.com/tylerjharden/ailerix/tree/41a3736eabf87d2ef324030b8b9874608f51ad94). Inspected the README, the repository root (no licence file) and `src/lib/system-one.ts` at the pinned commit; nothing was installed or run on the review host. The hosted site's home and docs pages were fetched (HTTP 200); no account was created and no routed request was sent. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
