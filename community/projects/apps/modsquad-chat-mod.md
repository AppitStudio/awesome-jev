# ModSquad by royharden (live-chat moderation copilot demo; Jev answers six questions per message, your policy in code acts)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Moderation copilot for streamers, built as a self-contained simulation: it plays a simulated Twitch/YouTube-style chat or a pasted log, and Jev checks each message in one request (toxicity score, spoiler, real question, spam, topic, bot-instruction attempt). Plain code applies your mod policy (hide, blur as spoiler, highlight, flag, suggest a timeout); an LLM only writes the end-of-stream recap and suggested answers. It never connects to real chat accounts or issues real bans.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/modsquad-chat-mod-bot) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/modsquad-chat-mod-bot#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-moderate/index.ts`](https://github.com/royharden/modsquad-chat-mod-bot/blob/50e13142eabf0b1a674b0a30fe8ff1bf8f4a50a2/supabase/functions/jev-moderate/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev labels every message; code applies the moderation policy; the LLM writes the recap. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Streamers or community tools exploring per-message moderation with thresholds they control.
- Mismatch: production moderation; this is a simulation that never touches real chats.

## How it works

`supabase/functions/jev-moderate/index.ts` posts each message with six questions to the TypeSafe System One API (`jev-1.13.0`, pinned). Integration evidence: [`supabase/functions/jev-moderate/index.ts`](https://github.com/royharden/modsquad-chat-mod-bot/blob/50e13142eabf0b1a674b0a30fe8ff1bf8f4a50a2/supabase/functions/jev-moderate/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/modsquad-chat-mod-bot && cd modsquad-chat-mod-bot
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/royharden/modsquad-chat-mod-bot#how-it-works](https://github.com/royharden/modsquad-chat-mod-bot#how-it-works)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 50e13142eabf](https://github.com/royharden/modsquad-chat-mod-bot/tree/50e13142eabf0b1a674b0a30fe8ff1bf8f4a50a2). Inspected the README and `supabase/functions/jev-moderate/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
