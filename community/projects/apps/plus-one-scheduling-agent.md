# Plus One by Maheswar Sahoo (Hacksgiving scheduling agent you Cc on emails; Jev reads the reply, code books the slot)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Fly.io Hacksgiving 2026 project: Cc Plus One on a "when are you free?" email and it replies in the thread with three times, then books the one the other person picks as a Google Calendar invite with a Meet link. The part that reads strangers' emails runs on its own Sprite that can call only a free/busy tool through Fly's gateway, and is reset to a clean checkpoint after every email. Jev answers narrow intent and slot questions with probabilities; code thresholds decide what may be booked, and anything outside your rules goes to your phone.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Maheswar-Sah00/plus-one) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://plusone-desk-b63c6.sprites.app) |
| Pricing and access | Free public live board; self-hosting is a free source build on your own Fly.io Sprites with Composio, Google Calendar and (optionally) a TypeSafe connector. Checked 2026-11-29. |
| Jev evidence | [`plusone/jev.py`](https://github.com/Maheswar-Sah00/plus-one/blob/79885db5ef294aad2714072e09d5fe1759df38a9/plusone/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Maheswar Sahoo](https://github.com/Maheswar-Sah00). Independently curated. |
| Format | Python web app on Fly.io Sprites |
| Platform and availability | Web board + email agent on Fly.io Sprites. |
| Jev's role | Jev labels each email's intent and picked slot; code rules decide what is booked; an Ollama model is the fallback without a Jev connector. |
| Requirements | Fly.io Sprites with Composio (Gmail/Calendar) and a TypeSafe connector; Ollama for the fallback. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want scheduling by email with strong prompt-injection containment.
- Mismatch: calendars other than Google Calendar.

## How it works

`plusone/jev.py` asks `jev-latest` through the Sprites gateway for an intent label and slot probabilities per email; without a Jev connector the same questions go to an Ollama model with a strict JSON schema. Integration evidence: [`plusone/jev.py`](https://github.com/Maheswar-Sah00/plus-one/blob/79885db5ef294aad2714072e09d5fe1759df38a9/plusone/jev.py).

## Get started

Open the live board, or follow the README to deploy your own two Sprites.

```sh
git clone https://github.com/Maheswar-Sah00/plus-one && cd plus-one
# see README to configure Sprites connectors and deploy
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live board: [plusone-desk-b63c6.sprites.app](https://plusone-desk-b63c6.sprites.app)

## Limits and data handling

Incoming emails are sent to TypeSafe (or Ollama) through the gateway; only free/busy data is reachable from the reader. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 79885db5ef29](https://github.com/Maheswar-Sah00/plus-one/tree/79885db5ef294aad2714072e09d5fe1759df38a9). Inspected the README, licence status (no licence file) and `plusone/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
