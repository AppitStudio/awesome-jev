# Yarvis by Abraham Robison (a local home assistant that screens WhatsApp and Gmail with Jev and turns real requests into a to-do list)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A single-user, local Jarvis-style assistant. It reads allowlisted WhatsApp chats and your Gmail inbox (read only), has Jev screen every message for spam, phishing and malicious content and ask whether each clean message holds an action item, rewrites each hit into a one-line to-do with `claude -p`, and stores the list in a Google Sheet shown by a React front end with a quarantine folder and controls.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aberson/yarvis) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/aberson/yarvis#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (MIT); TypeSafe and Claude usage on your own accounts. Checked 2026-12-05. |
| Jev evidence | [`server/src/ai/jev.ts`](https://github.com/aberson/yarvis/blob/85d8eeddcd66aa116b055c6703c75c1797ddac8d/server/src/ai/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Abraham Robison (aberson)](https://github.com/aberson). Independently curated. |
| Format | TypeScript (Node server + React front end) |
| Platform and availability | Local Node server + React web UI; build from source. |
| Jev's role | Screens each incoming message (spam, phishing, malicious) and decides whether it contains an action item; quarantined messages never reach the generating model. |
| Requirements | Node.js, a TypeSafe API key, the Claude CLI, Gmail read-only OAuth, a linked WhatsApp device and a Google Sheet. |
| License | [MIT](https://github.com/aberson/yarvis/blob/85d8eeddcd66aa116b055c6703c75c1797ddac8d/LICENSE) |

## When to use

- People who want a private, local to-do list pulled from their own WhatsApp and Gmail, with a cheap safety screen before any LLM sees a message.
- Mismatch: a hosted assistant or anything that sends replies; sources are read only, and WhatsApp goes through an unofficial client.

## How it works

`server/src/ai/jev.ts` sends each message to Jev with typed safety and action-item questions; `npm run yarvis -- doctor` probes the Jev key with a known phishing sample. Integration evidence: [`server/src/ai/jev.ts`](https://github.com/aberson/yarvis/blob/85d8eeddcd66aa116b055c6703c75c1797ddac8d/server/src/ai/jev.ts).

## Get started

Install, create the private config, then try fake mode before linking real accounts.

```sh
git clone https://github.com/aberson/yarvis.git && cd yarvis
npm install
npm run setup      # creates private/ and settings.json
npm run dev:fake   # fake mode, no real accounts
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Master plan and status: [github.com/aberson/yarvis/blob/85d8eeddcd66aa116b055c6703c75c1797ddac8d/docs/plans/master_plan.md](https://github.com/aberson/yarvis/blob/85d8eeddcd66aa116b055c6703c75c1797ddac8d/docs/plans/master_plan.md)

## Limits and data handling

Message text goes to TypeSafe for screening and clean action items to Claude. WhatsApp access uses Baileys, an unofficial WhatsApp Web client, so follow WhatsApp's terms. Live acceptance steps are still open in the author's plan.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 85d8eeddcd66](https://github.com/aberson/yarvis/tree/85d8eeddcd66aa116b055c6703c75c1797ddac8d). Inspected the README, LICENSE and `server/src/ai/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
