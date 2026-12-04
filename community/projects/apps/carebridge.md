# CareBridge by Anand Rajaram (older people ask for help by speaking in their own language; Jev sorts each request)

[All projects](../README.md) · [iOS apps](README.md#ios-apps)

Expo app with its own API: an older person records a request in their own language, on-device Whisper transcribes and translates it to English on the phone, and the server sorts it into food, medicine, transport, household or personal care with Jev so helpers see it in the right queue. Requests keep the original transcript and a step-by-step status history; without a TypeSafe key everything still works and requests are saved as not sorted yet.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anandrajaram21/CareBridge) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/anandrajaram21/CareBridge#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (MIT); Jev calls use your own TypeSafe key. Checked 2026-12-04. |
| Jev evidence | [`src/server/classify/jev.ts`](https://github.com/anandrajaram21/CareBridge/blob/3784146748d684ac00b8281b7478ea89095c2562/src/server/classify/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Anand Rajaram (anandrajaram21)](https://github.com/anandrajaram21). Independently curated. |
| Format | Expo (React Native) app + API routes |
| Platform and availability | iOS and Android (Expo development build; Expo Go cannot run the speech model); build from source. |
| Jev's role | Classifies each translated request into a care category on the server. |
| Requirements | Bun 1.2+, Node 22.13+, and Xcode or Android Studio; optional TypeSafe API key. The on-device Whisper model (~190 MB) downloads on first launch. |
| License | [MIT](https://github.com/anandrajaram21/CareBridge/blob/3784146748d684ac00b8281b7478ea89095c2562/LICENSE) |

## When to use

- Care organisations and volunteers prototyping a voice-first help line for older people.
- Mismatch: emergencies; it sorts requests, it does not dispatch help.

## How it works

`src/server/classify/jev.ts` uses `TypeSafeClient` from `@typesafe-ai/sdk` and calls `systemOne` with the questions in `src/server/classify/questions.ts`; `GET /api/health` reports whether classification is on. Integration evidence: [`src/server/classify/jev.ts`](https://github.com/anandrajaram21/CareBridge/blob/3784146748d684ac00b8281b7478ea89095c2562/src/server/classify/jev.ts).

## Get started

Install with Bun, optionally add your TypeSafe key, then build the iOS or Android dev client.

```sh
git clone https://github.com/anandrajaram21/CareBridge.git && cd CareBridge
bun install
cp .env.example .env   # optional TYPESAFE_API_KEY
bun run ios            # or: bun run android
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Screenshots: [github.com/anandrajaram21/CareBridge/tree/main/docs/screenshots](https://github.com/anandrajaram21/CareBridge/tree/main/docs/screenshots)

## Limits and data handling

Speech stays on the phone; the English transcript goes to TypeSafe for sorting when a key is set. Data is stored in a local SQLite database.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 3784146748d6](https://github.com/anandrajaram21/CareBridge/tree/3784146748d684ac00b8281b7478ea89095c2562). Inspected the README, LICENSE and `src/server/classify/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
