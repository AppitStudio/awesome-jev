# Break Glass by OoJae (family emergency agent on Fly.io Sprites: the only computer allowed to open the medical binder exists only during an incident; Jev decides what it may do without asking)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Emergency agent for one family. Scanning the card on the fridge and entering the family PIN pages everyone on call and creates a computer just for that incident; the Box connector is granted only to Sprites with that name prefix, so only it can open the family's medical binder, and it is deleted when the emergency is resolved. A second Sprite, the desk, plans the response: Jev decides what it may do without asking and Pinecone remembers what the family learned before. Only typed records cross between the two. Built for Fly.io Hacksgiving 2026; the live drill uses a made-up family.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OoJae/break-glass) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://bg-door-b642d.sprites.app/drill) |
| Pricing and access | Free source build and a live drill with a demo family; real use needs your own Fly.io Sprites, Box, TypeSafe, Pinecone and Pushover. Checked 2026-11-30. |
| Jev evidence | [`src/partners/jev.ts`](https://github.com/OoJae/break-glass/blob/7d17483602e640632e707f2220f1b7d403c6dae7/src/partners/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/_OoJae/status/2127305804189479388)). |
| Maintainer | [OoJae](https://github.com/OoJae). Independently curated. |
| Format | TypeScript (Bun) app for Fly.io Sprites |
| Platform and availability | Web app and agents on Fly.io Sprites. |
| Jev's role | Jev decides which actions the desk may take without asking a family member. |
| Requirements | Bun; Fly.io Sprites with Box, TypeSafe, Pinecone and Pushover connectors. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Families or builders exploring time-boxed, least-privilege access to sensitive records in an emergency.
- Mismatch: a certified medical-records or emergency system.

## How it works

`src/partners/jev.ts` sends a whole question set in one `POST /v1/systemone` through the Sprites gateway; the Sprite holds no TypeSafe key. Integration evidence: [`src/partners/jev.ts`](https://github.com/OoJae/break-glass/blob/7d17483602e640632e707f2220f1b7d403c6dae7/src/partners/jev.ts).

## Get started

Try the live drill (demo PIN in the README), or run the checks locally.

```sh
git clone https://github.com/OoJae/break-glass && cd break-glass
bun install
bun test
bunx tsc --noEmit -p .
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Video: [youtu.be/Pi4lZu2hCJM](https://youtu.be/Pi4lZu2hCJM)

## Limits and data handling

Incident details go to TypeSafe and Pinecone; the binder stays in your Box. Hackathon project. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 7d17483602e6](https://github.com/OoJae/break-glass/tree/7d17483602e640632e707f2220f1b7d403c6dae7). Inspected the README, licence status (no licence file) and `src/partners/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
