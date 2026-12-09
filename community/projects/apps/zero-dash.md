# Zero Dash by Frainer Encarnación (an analytics dashboard with an empty canvas that builds a view for each question, with Jev choosing and composing the layout through json-render)

[All projects](../README.md) · [Web apps](README.md#web-apps)

An ERP-style analytics app (Spanish-first, English starter questions work) whose canvas starts empty. You ask by typing, suggestion chips or browser voice input, and the app builds a view: a prepared or planner-written read-only query plan runs only against allowlisted fields on the server, passes fidelity and catalog checks, and renders from an approved React component registry via json-render. Results can be exported as PNG or PDF, and a Developer Mode shows the pipeline. When a question can't be answered faithfully, it shows an explicit unavailable state.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fraineralex/zero-dashboard) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://zerodash.fraineralex.dev) |
| Pricing and access | Free hosted demo, no account. Self-hosting is free under MIT; live Jev composition needs your own Vercel AI Gateway key (`AI_GATEWAY_API_KEY`), and without one the app uses its deterministic fallback. Checked 2026-12-09. |
| Jev evidence | [`app/api/compose/route.ts`](https://github.com/fraineralex/zero-dashboard/blob/c701f06f7fcaf689bf044f1a4fc51d89b7d4fe3f/app/api/compose/route.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/fraineralex/status/2130383193375195476)). |
| Maintainer | [Frainer Encarnación](https://github.com/fraineralex) ([@fraineralex](https://x.com/fraineralex)). Independently curated. |
| Format | Hosted web app (Next.js, TypeScript, json-render) |
| Platform and availability | Hosted demo (Next.js); source runs locally or on your own Vercel project. |
| Jev's role | Decides whether a request reuses, composes or can't be answered (capability gap), and composes layouts from bounded component candidates through json-render's experimental composer; it does not produce the numbers. |
| Requirements | Browser for the demo. Self-hosting: Node with pnpm; `AI_GATEWAY_API_KEY` for live Jev (`typesafe-ai/jev`) and planner calls. |
| License | [MIT](https://github.com/fraineralex/zero-dashboard/blob/c701f06f7fcaf689bf044f1a4fc51d89b7d4fe3f/LICENSE) |

## When to use

- A working reference for generative UI over business data where the model chooses layout but never authors the values.
- Mismatch: a BI tool for your own data; the demo uses its own sample ERP dataset.

## How it works

`app/api/compose/route.ts` creates json-render evaluators with model `typesafe-ai/jev` (through Vercel AI Gateway) to make the reuse/compose/gap decision and runs `experimental_composeSpec` to compose layouts; the server owns source selection, filters, grouping and arithmetic, and per-key throttles cap model-backed requests. Integration evidence: [`app/api/compose/route.ts`](https://github.com/fraineralex/zero-dashboard/blob/c701f06f7fcaf689bf044f1a4fc51d89b7d4fe3f/app/api/compose/route.ts).

## Get started

Open the hosted demo and ask "How is my payroll distributed?", or clone it and add a gateway key for live composition.

```sh
git clone https://github.com/fraineralex/zero-dashboard
cd zero-dashboard && pnpm install
cp .env.example .env.local   # set AI_GATEWAY_API_KEY
pnpm dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted demo: [zerodash.fraineralex.dev](https://zerodash.fraineralex.dev)
- Second deployment listed in the README: [jevdash.vercel.app](https://jevdash.vercel.app)
- Write-up: [www.fraineralex.dev/blog/zero-dash-generative-ui](https://www.fraineralex.dev/blog/zero-dash-generative-ui)

## Limits and data handling

The author notes that the featured payroll chart usually comes from a prepared plan and doesn't need Jev on every click. json-render's Jev composer is experimental and may change. Requests are throttled (20/min anonymous, 8/min model-backed per key).

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit c701f06f7fca](https://github.com/fraineralex/zero-dashboard/tree/c701f06f7fcaf689bf044f1a4fc51d89b7d4fe3f). Inspected the README, LICENSE, `.env.example` and `app/api/compose/route.ts` at the pinned commit, and the linked write-up; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
