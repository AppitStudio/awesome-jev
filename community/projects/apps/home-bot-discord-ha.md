# home-bot by Varshneya Bhushan (control Home Assistant from a Discord channel; Jev picks the command, code decides whether to run, ask or ignore)

[All projects](../README.md) · [Discord bots](README.md#discord-bots)

Self-hosted Discord bot for Home Assistant. Each message goes to Jev with the list of possible device commands; Jev says which command is meant and whether it is a command at all, and plain code runs it, offers buttons when the target or value is unclear, asks for confirmation when Jev is unsure, or does nothing. No language model writes text or chooses actions. Supports lights, climate, media players and switches; listens to one user in one channel.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Varshneyabhushan/home-bot) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Varshneyabhushan/home-bot#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (Docker); you supply a Home Assistant instance, a Discord bot and an OpenRouter key, whose Jev usage is billed by OpenRouter. Checked 2026-11-29. |
| Jev evidence | [`src/integrations/Jev/index.ts`](https://github.com/Varshneyabhushan/home-bot/blob/87e76a81f60d18306322aa0a59f1699e33c5bf27/src/integrations/Jev/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Varshneya Bhushan](https://github.com/Varshneyabhushan). Independently curated. |
| Format | TypeScript (Node.js) Discord bot |
| Platform and availability | Discord bot, self-hosted with Docker next to Home Assistant. |
| Jev's role | Jev classifies each message against the available commands and devices; deterministic code acts on the probabilities and never lets a model call Home Assistant directly. |
| Requirements | Docker, a Home Assistant long-lived token for a non-admin user, a Discord bot token, and an OpenRouter API key. |
| License | [MIT](https://github.com/Varshneyabhushan/home-bot/blob/87e76a81f60d18306322aa0a59f1699e33c5bf27/LICENSE) |

## When to use

- Home Assistant users who want chat control without letting an LLM pick actions.
- Mismatch: multi-user households; the bot listens to one user in one channel.

## How it works

`src/integrations/Jev/index.ts` posts the message and candidate commands to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with model `typesafe/jev-1.14` (from `sample.env`); the Discord adapter turns the answer into an action, buttons or no-op. Integration evidence: [`src/integrations/Jev/index.ts`](https://github.com/Varshneyabhushan/home-bot/blob/87e76a81f60d18306322aa0a59f1699e33c5bf27/src/integrations/Jev/index.ts).

## Get started

Clone, fill in `.env` and the secrets folder, then start it with Docker Compose.

```sh
git clone https://github.com/Varshneyabhushan/home-bot.git && cd home-bot
cp sample.env .env        # then edit it
mkdir -m 700 secrets      # ha-token, discord-token, jev-key
docker compose up -d --build
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Message examples table: [github.com/Varshneyabhushan/home-bot#what-it-does](https://github.com/Varshneyabhushan/home-bot#what-it-does)

## Limits and data handling

Message text and device names go to OpenRouter/TypeSafe. Created 2026-11-28; early project.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 87e76a81f60d](https://github.com/Varshneyabhushan/home-bot/tree/87e76a81f60d18306322aa0a59f1699e33c5bf27). Inspected the README, LICENSE, `sample.env` and `src/integrations/Jev/index.ts` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
