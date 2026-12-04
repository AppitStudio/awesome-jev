# Jevtore by Moes (voice-ordering kiosk demos for a burger bar, a café and a cantina, with Jev reading each order)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Three voice-ordering kiosk demos in one React app: a burger bar with multilingual ordering and live photo swaps, a café with a two-way buyer and barista dialogue and a tip prompt, and a cantina with an allergy and ingredient spotlight, dietary filters and multi-guest tables. Gemini Live handles speech and voice replies, while Jev decides what each utterance asks for (add or remove an item, which burger, which topping) and the kiosk updates the order.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/moeghashim/interactive-menu) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/moeghashim/interactive-menu#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); Jev and Gemini calls use your own keys. Checked 2026-12-04. |
| Jev evidence | [`server/jev.ts`](https://github.com/moeghashim/interactive-menu/blob/9904465d21bd7b812cf93ffeea64b20768d254ec/server/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Moes (moeghashim)](https://github.com/moeghashim). Independently curated. |
| Format | React + Vite web app with a Node backend |
| Platform and availability | Local web app (React 19 + Vite, Node backend on :3001); build from source. |
| Jev's role | Interprets each customer utterance with typed Choice and Noul questions (order action, item, toppings) that drive the order state. |
| Requirements | Node.js and pnpm; optional TypeSafe API key and Google Gemini API key (without a TypeSafe key the kiosks run in a local demo mode). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Builders prototyping voice ordering for restaurants and kiosks who want typed order decisions instead of free-form LLM output.
- Mismatch: a production POS; these are demos with fixed menus.

## How it works

`server/jev.ts` (plus `server/cafeJev.ts` and `server/mexicanJev.ts`) uses `TypeSafeClient` from `@typesafe-ai/sdk` and sends the latest speech with `choice` and `noul` questions in one `systemOne` call (model `jev-latest`), then applies the answers to the order. Integration evidence: [`server/jev.ts`](https://github.com/moeghashim/interactive-menu/blob/9904465d21bd7b812cf93ffeea64b20768d254ec/server/jev.ts).

## Get started

Install, copy the env file and start the backend and Vite together; enter keys in the Settings modal or `.env`.

```sh
git clone https://github.com/moeghashim/interactive-menu && cd interactive-menu
pnpm install
cp .env.example .env   # optional TYPESAFE_API_KEY, GEMINI_API_KEY
pnpm run dev           # http://localhost:5173/  (/cafe, /mexican)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Routes: `/` burgers, `/cafe` café, `/mexican` cantina (see README)

## Limits and data handling

Speech goes to Google Gemini Live and utterance text to TypeSafe when keys are set. Demo menus only. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 9904465d21bd](https://github.com/moeghashim/interactive-menu/tree/9904465d21bd7b812cf93ffeea64b20768d254ec). Inspected the README, licence status (no licence file) and `server/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
