# Scapegoat by Dflame (Hacksgiving email agent that answers the emails you avoid, each on its own sealed Sprite; Jev reads the replies)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 email agent: forward an email you dread and Scapegoat drafts and sends the reply from a Fly.io Sprite created for that one email, whose network is locked to a single gate; nothing goes out until you reply AMEN. Jev reads what kind of email it is and each reply from the other side, deciding whether to push back, ask or absolve, with open models as a labelled fallback. The README documents a full live run including a refused hijack attempt and disk rollback.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/iamdflame/scapegoat) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://sin-confessor-b6wbw.sprites.app) |
| Pricing and access | Free to try by forwarding an email (per the README); self-hosting needs your own Fly.io Sprites and connectors. Checked 2026-11-29. |
| Jev evidence | [`src/shared/jev.ts`](https://github.com/iamdflame/scapegoat/blob/5613b97ab681e864d74ea081da8cf6968f91fa08/src/shared/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Dflame](https://github.com/iamdflame). Independently curated. |
| Format | TypeScript (Node.js) |
| Platform and availability | Web app and email (AgentMail) on Fly.io Sprites. |
| Jev's role | Jev classifies the email and reads each reply to choose the next step; your AMEN approves sending. |
| Requirements | Node.js; Fly.io Sprites with TypeSafe, mail and Apify connectors for live use. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want a supervised agent for awkward emails such as refund disputes.
- Mismatch: unsupervised sending; every reply waits for AMEN.

## How it works

`src/shared/jev.ts` asks Jev typed questions through the Sprites TypeSafe connector and routes on thresholds; if TypeSafe isn't reachable the same questions go to open models whose probabilities are averaged and labelled as such. Integration evidence: [`src/shared/jev.ts`](https://github.com/iamdflame/scapegoat/blob/5613b97ab681e864d74ea081da8cf6968f91fa08/src/shared/jev.ts).

## Get started

Run the tests and the local stand-in, or forward an email to the live address.

```sh
git clone https://github.com/iamdflame/scapegoat && cd scapegoat
npm install && npm test
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Finished run: [sin-confessor-b6wbw.sprites.app/s/c01d09](https://sin-confessor-b6wbw.sprites.app/s/c01d09)
- Film: [sin-confessor-b6wbw.sprites.app/film](https://sin-confessor-b6wbw.sprites.app/film)

## Limits and data handling

Forwarded emails and replies are processed by TypeSafe (or fallback models). Hackathon project. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 5613b97ab681](https://github.com/iamdflame/scapegoat/tree/5613b97ab681e864d74ea081da8cf6968f91fa08). Inspected the README and `src/shared/jev.ts` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
