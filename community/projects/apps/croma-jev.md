# Croma + TypeSafe AI by Croma Labs (open GovTech Hackathon 2026 template where Jev triages Colombian public records)

[All projects](../README.md) · [Web apps](README.md#web-apps)

An open template from the GovTech Hackathon 2026: Croma's API pulls official Colombian public records (court rulings, public contracts, government procedures, employment programmes), Jev answers short yes/no questions about each record with a probability, and a readable rules table decides what to do. Records Jev is unsure about go to a human-review queue, with a slider for how sure Jev must be and a link to the official document for every case. Spanish UI and docs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/croma-labs/croma-jev) |
| Tags | `Open source` · `Free source build` |
| Product homepage | [Product homepage](https://typesafe.usecroma.com) |
| Pricing and access | The hosted demo page loaded without sign-in on 2026-12-12. Self-hosting is a free source build that needs a Croma API key (Croma credits) and your own TypeSafe key for live questions. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/croma-labs/croma-jev/blob/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/lib/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Croma Labs](https://github.com/croma-labs) ([usecroma.com](https://usecroma.com)). Independently curated. |
| Format | Next.js web app (TypeScript) |
| Platform and availability | Web (Next.js); hosted demo at typesafe.usecroma.com, or run locally with Node.js 22+ and pnpm. Spanish-language UI. |
| Jev's role | Answers yes/no questions about each official record (for example, did the Court protect a right?) with a probability; written rules turn the answers into an action, and anything Jev is unsure about goes to a person. |
| Requirements | Node.js 22+ and pnpm; a Croma API key (hackathon account) to refresh data and a TypeSafe API key for the live box. Saved answers ship in the repo, so the page works without keys. |
| License | [MIT](https://github.com/croma-labs/croma-jev/blob/93710087c01c24659cb29e2dc6ca41ce43fa8649/LICENSE) |

## When to use

- Showing how calibrated yes/no answers plus visible rules can triage public-sector records, with a human queue for the unsure cases.
- Mismatch: complete datasets (each challenge ships a sample of about 100 records) or decisions that need legal review.

## How it works

`src/lib/jev.ts` calls TypeSafe through the official `@typesafe-ai/sdk` client; `src/lib/judge.ts` turns each probability into yes/no/unsure and applies the rules, and each challenge's questions and rules live in `src/tracks/`. Integration evidence: [`src/lib/jev.ts`](https://github.com/croma-labs/croma-jev/blob/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/lib/jev.ts).

## Get started

Clone, install, copy `.env.example` to `.env.local` with your Croma and TypeSafe keys, then start the dev server.

```sh
git clone https://github.com/croma-labs/croma-jev.git && cd croma-jev
pnpm install
cp .env.example .env.local   # CROMA + TYPESAFE keys
pnpm dev   # http://localhost:3021
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted demo: [typesafe.usecroma.com](https://typesafe.usecroma.com)
- Challenge definitions (questions + rules): [github.com/croma-labs/croma-jev/tree/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/tracks](https://github.com/croma-labs/croma-jev/tree/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/tracks)
- Rules engine: [github.com/croma-labs/croma-jev/blob/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/lib/judge.ts](https://github.com/croma-labs/croma-jev/blob/93710087c01c24659cb29e2dc6ca41ce43fa8649/src/lib/judge.ts)

## Limits and data handling

Each challenge is a sample of about a hundred records, and the rules are examples. Court rulings are public documents and can name the people in the case, as published by the Court. Text typed into the live box is sent to TypeSafe; refreshing data spends Croma credits. Jev can be wrong, which is why unsure cases go to a person.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 93710087c01c](https://github.com/croma-labs/croma-jev/tree/93710087c01c24659cb29e2dc6ca41ce43fa8649). Inspected the README, LICENSE and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
