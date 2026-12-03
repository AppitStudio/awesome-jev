# Lurka by Cargo (paste an X post and Jev sorts everyone who engaged to tell you how many could buy from you)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Web app: paste a link to a post on X and Lurka reads everyone who replied, reposted or quoted it, has Jev sort each person by role and how likely they are to buy what the author sells, sets aside creators, bots and paid promoters, and answers with how many engaged and how many could buy, in about a minute. The free public answer needs no sign-up and never names anyone; signing in with Cargo shows the people, their companies and contact routes in your Cargo workspace. Also has a weekly leaderboard, an `@lurka_ai` reply bot and an `npx lurka-ai check` command for coding agents.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/getcargohq/lurka) |
| Tags | `Open source` · `Freemium` · `Commercial` |
| Product homepage | [Product homepage](https://lurka.ai/) |
| Pricing and access | Public checks are free with no sign-up (the README's default cap is five new checks per visitor per day). Named results, the CLI and self-hosting run on Cargo workspace credits ([Cargo pricing](https://www.getcargo.ai/pricing)). MIT source. Checked 2026-12-04. |
| Jev evidence | [`src/server/pipeline/judge.ts`](https://github.com/getcargohq/lurka/blob/e6fdcd892933dd9fc2afb3c4b1d648d90100f4c3/src/server/pipeline/judge.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Commercial: the free public check is backed by Cargo, and signed-in use spends paid Cargo credits. Discovered via X ([post](https://x.com/aureeaubert/status/2128550118739820591)). |
| Maintainer | [Cargo (getcargohq)](https://github.com/getcargohq). Independently curated. |
| Format | Next.js web app + npm CLI |
| Platform and availability | Hosted web app at lurka.ai; self-hostable Next.js app on Vercel; npm CLI `lurka-ai`. |
| Jev's role | Judges each engaged person's role and likelihood to buy; people scoring at least 0.7 who are not set aside count as possible buyers. |
| Requirements | A link to a public X post. Self-hosting or the CLI needs a Cargo account and API token (TypeSafe and OpenAI run on Cargo's managed connectors). |
| License | [MIT](https://github.com/getcargohq/lurka/blob/e6fdcd892933dd9fc2afb3c4b1d648d90100f4c3/LICENSE) |

## When to use

- Founders and marketers who want to know whether a launch post reached possible buyers, not just impressions.
- Mismatch: private accounts or likes; the README notes likes are private on X, so only replies, reposts and quotes are read.

## How it works

`src/server/pipeline/judge.ts` runs Cargo's `typesafe` connector (`evaluate`) to ask Jev three questions about each person, with retries; the rest of the pipeline reads engagers through Cargo's X connector, runs a paid-promoter check and builds the public answer. Integration evidence: [`src/server/pipeline/judge.ts`](https://github.com/getcargohq/lurka/blob/e6fdcd892933dd9fc2afb3c4b1d648d90100f4c3/src/server/pipeline/judge.ts).

## Get started

Try it on lurka.ai, or run the same check from a coding agent with the CLI.

```sh
npx lurka-ai check https://x.com/name/status/123        # prints who engaged and the cost
npx lurka-ai check https://x.com/name/status/123 --yes  # sorts everyone, warmest first
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Leaderboard: [lurka.ai/leaderboard](https://lurka.ai/leaderboard)
- Pipeline docs: [github.com/getcargohq/lurka/blob/main/docs/pipeline.md](https://github.com/getcargohq/lurka/blob/main/docs/pipeline.md)
- Launch post: [x.com/aureeaubert/status/2128550118739820591](https://x.com/aureeaubert/status/2128550118739820591)

## Limits and data handling

Public profiles and posts of people who engaged go to Cargo, TypeSafe and OpenAI. Public answers paraphrase and never name people; signed-in results are stored in your Cargo workspace. Buyer counts are model judgments, not verified intent.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit e6fdcd892933](https://github.com/getcargohq/lurka/tree/e6fdcd892933dd9fc2afb3c4b1d648d90100f4c3). Inspected the README, MIT LICENSE, `src/server/pipeline/judge.ts` and the npm package `lurka-ai` (0.1.1, MIT) at the pinned commit and loaded lurka.ai; no check was run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
