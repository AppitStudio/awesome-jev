# goFate! by cp-yu (a ten-minute life-simulation web game where Jev sets the odds when you push a life in a direction and an LLM only writes the story)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Chinese-language browser game that plays one life from birth to death or age 100 in about ten minutes. You pick talents, attributes and personality points, then from age 9 you can type a direction to push the life in. Jev turns each push into a seven-level score whose probabilities give the success chance (kept between 2% and 98%), and a seeded dice roll decides. In years you don't push, Jev judges which candidate events fit the person's life, and whether a long-term goal is due or lost. A separate chat model only writes the text. Event and talent data come from the MIT-licensed remake project.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cp-yu/goFate-) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/cp-yu/goFate-#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe key and an OpenAI-compatible chat model key; usage is billed to your accounts. Checked 2026-12-07. |
| Jev evidence | [`src/foundation/judge.ts`](https://github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/src/foundation/judge.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [cp-yu](https://github.com/cp-yu). Independently curated. |
| Format | TypeScript web app (React, Vite, Node.js) |
| Platform and availability | Self-hosted web app (Node.js server plus Vite front end), local by default; no public demo found. |
| Jev's role | Gives the success odds for each push as a seven-level score, judges whether candidate events fit the life with yes/no questions, and reads the effect of new events on attributes. |
| Requirements | Node.js 22.21+, a TypeSafe API key and an OpenAI-compatible chat model key. |
| License | [MIT](https://github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/LICENSE) |

## When to use

- Players and developers curious how a decision model can act as the referee of a story game while an LLM writes the prose.
- Mismatch: players who want an English interface or a hosted version; it is Chinese only and self-hosted.

## How it works

`src/foundation/judge.ts` wraps `TypeSafeClient.systemOne` from `@typesafe-ai/sdk` (default model `jev-latest`); `src/gameplay/push.ts` sends a `score` question for each push and `src/gameplay/advance.ts` sends `noul` questions on event fit and goal status, then the dice roll and rules run in code. Integration evidence: [`src/foundation/judge.ts`](https://github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/src/foundation/judge.ts).

## Get started

Clone, add your two keys to `.env`, build and start the server, then open it in a browser.

```sh
git clone https://github.com/cp-yu/goFate-.git && cd goFate-
npm install
# .env: TYPE_SAFE_API_KEY=...  LLM_API_KEY=...  LLM_BASE_URL=...  LLM_MODEL=...
npm run build && npm start   # http://127.0.0.1:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Push odds logic: [github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/src/gameplay/push.ts](https://github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/src/gameplay/push.ts)
- Third-party data notice: [github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/data/THIRD_PARTY_NOTICES.md](https://github.com/cp-yu/goFate-/blob/f9a4127ae8d8a965d2164d9c5429598bc9399332/data/THIRD_PARTY_NOTICES.md)

## Limits and data handling

Game state and your typed wishes go to TypeSafe and to your chat model provider. There are no accounts; if you open it to your network, anyone with the link can play that life. The maintainer notes players who read the code can pick seeds and predict dice.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit f9a4127ae8d8](https://github.com/cp-yu/goFate-/tree/f9a4127ae8d8a965d2164d9c5429598bc9399332). Inspected the README, LICENSE and `src/foundation/judge.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
