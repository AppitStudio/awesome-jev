# One search bar, 210 agents by Gabriel Rojas (demo bank where Jev routes each search to one of 210 banking agents in a single call, with a measured eval)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Next.js demo of a fictional bank, San Sebastian, with one search bar in front of 210 banking agents. As you type, Jev picks an agent and returns a probability for each option; below a 60% cutoff the page offers the top choices instead of guessing. Agent cards and their sample replies are examples, and all payments and account changes are fake. The README reports 97.3% routing accuracy on 300 test queries written without seeing the agent descriptions (1,500 live calls), a median of 204 ms, and a side-by-side against Claude Haiku 5.5 with all options as tools, including the bars it missed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gabrielrojasnyc/banking-intent-router) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://banking-intent-router.vercel.app/) |
| Pricing and access | Free hosted demo with sample data; self-hosting live routing needs a Vercel AI Gateway credential with credit. Checked 2026-12-01. |
| Jev evidence | [`src/router/decide.ts`](https://github.com/gabrielrojasnyc/banking-intent-router/blob/c567ed6deb241a57a47a2cbda1d50e0e6637934c/src/router/decide.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/gabrielrojasatx/status/2127766935068614730)). |
| Maintainer | Gabriel Rojas ([gabrielrojasnyc](https://github.com/gabrielrojasnyc); [@gabrielrojasatx](https://x.com/gabrielrojasatx) on X). Independently curated. |
| Format | Next.js web app (TypeScript) |
| Platform and availability | Hosted web demo on Vercel; also runs locally with Node.js. |
| Jev's role | Chooses the agent for each query from 210 options and supplies the confidence used for the clarify-or-route cutoff. |
| Requirements | Node.js; a Vercel AI Gateway credential for live routing (gallery and walkthroughs work without one). |
| License | [MIT](https://github.com/gabrielrojasnyc/banking-intent-router/blob/c567ed6deb241a57a47a2cbda1d50e0e6637934c/LICENSE) |

## When to use

- Product teams weighing a decision model against tool-calling LLMs for routing to hundreds of agents.
- Mismatch: a banking product; every agent reply is sample content.

## How it works

`src/router/decide.ts` sends the query and the 210 agent options to Jev (`typesafe-ai/jev`) through Vercel AI Gateway and applies the confidence cutoff. Integration evidence: [`src/router/decide.ts`](https://github.com/gabrielrojasnyc/banking-intent-router/blob/c567ed6deb241a57a47a2cbda1d50e0e6637934c/src/router/decide.ts).

## Get started

Try the hosted demo, or run locally; `npm test` and the eval rescore need no credential.

```sh
git clone https://github.com/gabrielrojasnyc/banking-intent-router && cd banking-intent-router
npm install && npm run dev
npm test && npm run eval -- --rescore
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [banking-intent-router.vercel.app/](https://banking-intent-router.vercel.app/)
- Eval results: [github.com/gabrielrojasnyc/banking-intent-router/tree/main/eval/results](https://github.com/gabrielrojasnyc/banking-intent-router/tree/main/eval/results)

## Limits and data handling

Search text goes to Vercel AI Gateway and TypeSafe. Compound requests split probability and usually end in a clarifying choice. Results are the author's own measurements.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit c567ed6deb24](https://github.com/gabrielrojasnyc/banking-intent-router/tree/c567ed6deb241a57a47a2cbda1d50e0e6637934c). Inspected the README, LICENSE and `src/router/decide.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
