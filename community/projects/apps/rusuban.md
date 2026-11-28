# Rusuban by Blockchain Oracle (personal agent on its own Fly.io Sprite; Jev sorts what needs you and checks every action against your own words)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 personal agent (留守番, "house-sitter") that reads Gmail, Calendar, Drive, Slack and Box through Sprites connectors, so no provider key sits on its machine. Jev decides whether each item needs you, how urgent it is, whether money is owed and whether a watched page matches; models only draft. Every outward action (reply, claim, phone call, pull request) becomes an approval card, and Jev also judges whether your own words asked for the action before a rule may skip a card. Web, iPhone, Android and Mac clients.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Blockchain-Oracle/rusuban) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://rusuban.xyz) |
| Pricing and access | Rusuban Cloud gives a free 24-hour agent with no sign-up (per rusuban.xyz); self-hosting is free source (MIT) on your own Fly.io Sprite with your connector accounts (TypeSafe, Google, Slack, Box, Pinecone, model providers, optional Twilio). Checked 2026-11-29. |
| Jev evidence | [`apps/agent/src/integrations/jev.ts`](https://github.com/Blockchain-Oracle/rusuban/blob/3e7105c0f980b93db2de4811667a39264738cb43/apps/agent/src/integrations/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Blockchain Oracle](https://github.com/Blockchain-Oracle). Independently curated. |
| Format | TypeScript monorepo (agent, apps, site) |
| Platform and availability | Web app plus iPhone, Android and Mac clients; the agent runs on a Fly.io Sprite. |
| Jev's role | Jev makes every judgement call in triage, watchers and the trust check behind approval rules; LLMs draft and code enforces the approval flow. |
| Requirements | pnpm and Node.js to build; a Fly.io Sprite and connector accounts to run your own agent. |
| License | [MIT](https://github.com/Blockchain-Oracle/rusuban/blob/3e7105c0f980b93db2de4811667a39264738cb43/LICENSE) |

## When to use

- People who want an inbox agent that drafts but never sends without an approval card.
- Mismatch: fully autonomous assistants; every outward action waits for you.

## How it works

`apps/agent/src/integrations/jev.ts` posts state and typed questions to TypeSafe through the Sprites connector, and `apps/agent/src/modules/items/triage.ts` turns the answers into inbox priorities; email text the model read can't become an owner fact. Integration evidence: [`apps/agent/src/integrations/jev.ts`](https://github.com/Blockchain-Oracle/rusuban/blob/3e7105c0f980b93db2de4811667a39264738cb43/apps/agent/src/integrations/jev.ts).

## Get started

Try Rusuban Cloud from the site, or build from source with pnpm.

```sh
git clone https://github.com/Blockchain-Oracle/rusuban && cd rusuban
pnpm install && pnpm test
pnpm --filter @rusuban/app web
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev docs: [rusuban.xyz/docs/jev](https://rusuban.xyz/docs/jev)
- Site: [rusuban.xyz](https://rusuban.xyz)

## Limits and data handling

Connected mail, calendar, files and messages are processed by TypeSafe and the chosen model provider. Phone calls use your own Twilio number and start only after approval.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 3e7105c0f980](https://github.com/Blockchain-Oracle/rusuban/tree/3e7105c0f980b93db2de4811667a39264738cb43). Inspected the README, LICENSE and `apps/agent/src/integrations/jev.ts` at the pinned commit and confirmed rusuban.xyz loads (HTTP 200); nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
