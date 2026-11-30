# Julius Money for Hacksgiving by Spenser Hale (budget check-ins on Telegram from a Fly.io Sprite; Jev picks the category for uncategorized purchases)

[All projects](../README.md) · [Telegram bots](README.md#telegram-bots)

Hacksgiving edition of Julius Money: a Sprite reads a spending register from Box, asks on Telegram whether an upcoming subscription is still worth it, checks in on recent and uncategorized purchases, and flags spending that needs a budget change; you press a button, give a reason or ask a question. Jev picks the category for uncategorized purchases, with TypeSafe's companion-Noul thresholds deciding when a person chooses instead, and Ollama writes the sentence Julius says. Without Telegram the same check-ins live in a private web inbox; a static walkthrough runs on fictional data.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/spenserhale/JuliusMoneyHacksgiving) |
| Tags | `Source available` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://hacksgiving.julius.money/) |
| Pricing and access | Hacksgiving demo; the source and bundled Julius Money SDK are proprietary and shown for inspection and local evaluation only. Bring your own TypeSafe, Telegram and Ollama setup. Checked 2026-11-30. |
| Jev evidence | [`src/typesafe.ts`](https://github.com/spenserhale/JuliusMoneyHacksgiving/blob/ea90ea0e05551106b09a1d020fe4775eea31cf1c/src/typesafe.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Spenser Hale](https://github.com/spenserhale) (Julius Money). Independently curated. |
| Format | TypeScript (Bun) app |
| Platform and availability | Telegram bot and web inbox on a Fly.io Sprite; static demo site. |
| Jev's role | Jev categorizes uncategorized purchases; below the confidence thresholds the owner decides. |
| Requirements | Bun 1.4.4; for live use a Fly.io Sprite, Box, Telegram bot, TypeSafe and Ollama access. |
| License | [Proprietary (source available for inspection and local evaluation; see NOTICE)](https://github.com/spenserhale/JuliusMoneyHacksgiving/blob/ea90ea0e05551106b09a1d020fe4775eea31cf1c/NOTICE) |

## When to use

- People who want a light-touch budgeting assistant that asks before changing anything.
- Mismatch: reuse of the code; it is proprietary.

## How it works

`src/typesafe.ts` creates a judge that calls TypeSafe with the published companion-Noul thresholds; `src/assistant.ts` uses it for categorization. Integration evidence: [`src/typesafe.ts`](https://github.com/spenserhale/JuliusMoneyHacksgiving/blob/ea90ea0e05551106b09a1d020fe4775eea31cf1c/src/typesafe.ts).

## Get started

Run the two-minute local demo on the bundled fictional register.

```sh
git clone https://github.com/spenserhale/JuliusMoneyHacksgiving && cd JuliusMoneyHacksgiving
bun install --frozen-lockfile
bun run demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Walkthrough: [hacksgiving.julius.money/](https://hacksgiving.julius.money/)

## Limits and data handling

Purchase descriptions go to TypeSafe and Ollama; the register stays in your Box. Not open source: the NOTICE reserves all rights beyond inspection and local evaluation.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit ea90ea0e0555](https://github.com/spenserhale/JuliusMoneyHacksgiving/tree/ea90ea0e05551106b09a1d020fe4775eea31cf1c). Inspected the README, LICENSE and `src/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
