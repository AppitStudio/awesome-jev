# Dealbot by Hem Bahadur Pun (Hacksgiving Telegram sales agent for one-off sellers; Jev decides, the writer talks, code enforces)

[All projects](../README.md) · [Telegram bots](README.md#telegram-bots)

Fly.io Hacksgiving 2026 project: a personal sales agent that answers buyer DMs on Telegram from your live stock (built for second-hand phones). Jev decides buyer type, intent, next step and follow-up; a writer model only words the replies; code enforces the rules, so it bargains above your floor without ever sending the floor price to the language model, holds items for ready buyers, says "sorry, it's sold" kindly and messages waitlisted buyers first when a similar item arrives. A seller dashboard shows every decision with Jev's probabilities.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hempun10/dealbot) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/hempun10/dealbot#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; you run it on your own Fly.io Sprite with a Telegram bot, a TypeSafe key and an LLM key. Checked 2026-11-29. |
| Jev evidence | [`apps/server/src/providers/jev.rs`](https://github.com/hempun10/dealbot/blob/4882b33f890df246fc36573d5357842a5f2f9253/apps/server/src/providers/jev.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Hem Bahadur Pun](https://github.com/hempun10). Independently curated. |
| Format | Rust server + TypeScript dashboard |
| Platform and availability | Telegram bot on one Fly.io Sprite (Rust server + web dashboard). |
| Jev's role | Jev makes each decision about a buyer message; code enforces prices and holds; an LLM writes the wording. |
| Requirements | A Fly.io Sprite, a Telegram bot token, a TypeSafe API key and an LLM key. |
| License | [MIT](https://github.com/hempun10/dealbot/blob/4882b33f890df246fc36573d5357842a5f2f9253/LICENSE) |

## When to use

- One-off sellers handling many buyer DMs.
- Mismatch: shops with large catalogues or payment handling.

## How it works

`apps/server/src/providers/jev.rs` posts each buyer message with Choice, Score and Noul questions to `{base}/v1/systemone`; the server applies the policy thresholds and logs every decision to the dashboard. Integration evidence: [`apps/server/src/providers/jev.rs`](https://github.com/hempun10/dealbot/blob/4882b33f890df246fc36573d5357842a5f2f9253/apps/server/src/providers/jev.rs).

## Get started

Configure the env file and deploy to a Sprite as the README describes.

```sh
git clone https://github.com/hempun10/dealbot && cd dealbot
cp .env.example .env   # Telegram, TypeSafe and LLM keys
# build and deploy to a Fly.io Sprite: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dashboard screenshot: [github.com/hempun10/dealbot/blob/main/docs/images/dashboard.png](https://github.com/hempun10/dealbot/blob/main/docs/images/dashboard.png)

## Limits and data handling

Buyer messages go to TypeSafe and the writer model; the floor price is never sent to the language model.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 4882b33f890d](https://github.com/hempun10/dealbot/tree/4882b33f890df246fc36573d5357842a5f2f9253). Inspected the README, LICENSE and `apps/server/src/providers/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
