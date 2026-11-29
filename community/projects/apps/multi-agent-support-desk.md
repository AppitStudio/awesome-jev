# Multi-Agent Support Desk by royharden (Jev triages each ticket, code routes it to a specialist LLM agent or a human queue)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Customer-support demo where Jev triages every incoming message first, in one request: department, frustration, urgency and whether a human is needed. Routing code then sends the ticket to one of three specialist LLM agents (billing, technical, account) that draft cited replies from a small knowledge base, or to a human escalation queue; replies that fail a confidence and citation check also go to a human. Customers are simulated and nothing is sent.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/multi-agent-support-desk) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/multi-agent-support-desk#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/triage/index.ts`](https://github.com/royharden/multi-agent-support-desk/blob/c4634057befa29f114d3731308bb9425d1138d82/supabase/functions/triage/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev is the triage step; thresholds in code route the ticket; LLM agents only draft replies. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teams prototyping support routing with a cheap first pass before LLM agents.
- Mismatch: live helpdesks; customers and accounts are simulated.

## How it works

`supabase/functions/triage/index.ts` calls the TypeSafe System One API (`jev-1.13.0`) with four questions per ticket and a daily call limit. Integration evidence: [`supabase/functions/triage/index.ts`](https://github.com/royharden/multi-agent-support-desk/blob/c4634057befa29f114d3731308bb9425d1138d82/supabase/functions/triage/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/multi-agent-support-desk && cd multi-agent-support-desk
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/royharden/multi-agent-support-desk#architecture](https://github.com/royharden/multi-agent-support-desk#architecture)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit c4634057befa](https://github.com/royharden/multi-agent-support-desk/tree/c4634057befa29f114d3731308bb9425d1138d82). Inspected the README and `supabase/functions/triage/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
