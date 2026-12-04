# Decision Arena by Matin SenPai (put decision models such as Jev and LLMs on the same questions and compare accuracy, speed and cost)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Local web app with no runtime dependencies: add providers and models in the UI, pick a dataset (or your own), press Start and watch a leaderboard of accuracy, latency and cost fill in. Decision models use the Jev request shape (`model`, `state`, `questions`), and LLMs go through the OpenAI or Anthropic formats; two offline demo models let you try it without keys.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/MatinSenPai/decision-arena) |
| Maintainer | [Matin SenPai (MatinSenPai)](https://github.com/MatinSenPai). Independently curated. |
| Format | Node.js web app (no npm install) |
| Requirements | Node.js 24.2+; keys for the providers you add. |
| License | [MIT](https://github.com/MatinSenPai/decision-arena/blob/9a826691ef41546df6f4be76fed82baff7068c3a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers.ts`](https://github.com/MatinSenPai/decision-arena/blob/9a826691ef41546df6f4be76fed82baff7068c3a/src/providers.ts) at the pinned commit. |

## When to use

- Teams choosing between a decision model and an LLM for a classification task on their own data.
- Mismatch: TypeSafe-direct users; you need a Jev-compatible host or custom endpoint.

## How it works

`src/providers.ts` sends decision questions in the Jev shape to a provider's decisions endpoint. Its Jev preset is Paasta Cloud, a third-party host; a custom endpoint with a per-model path can point at another Jev-compatible API such as OpenRouter's Decisions. There is no TypeSafe preset. Integration evidence: [`src/providers.ts`](https://github.com/MatinSenPai/decision-arena/blob/9a826691ef41546df6f4be76fed82baff7068c3a/src/providers.ts).

## Get started

Clone and start; the app opens with offline demo models.

```sh
git clone https://github.com/MatinSenPai/decision-arena && cd decision-arena
npm start   # http://127.0.0.1:5177
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results page screenshot: [github.com/MatinSenPai/decision-arena/blob/main/docs/results.png](https://github.com/MatinSenPai/decision-arena/blob/main/docs/results.png)

## Limits and data handling

Questions go to the providers you configure. Jev through Paasta Cloud is a third-party resale, not verified here.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 9a826691ef41](https://github.com/MatinSenPai/decision-arena/tree/9a826691ef41546df6f4be76fed82baff7068c3a). Inspected the README, LICENSE and `src/providers.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
