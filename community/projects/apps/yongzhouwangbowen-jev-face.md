# JevFace by Wang bowen (a browser experiment where Jev turns each edit of your text into 52 facial actions and head movement on a live 3D face)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Next.js experiment in model-driven facial feedback. As you type, each text revision is scored by Jev against 52 ARKit-compatible facial actions plus three head axes, and the answers drive a 3D avatar directly, with no emotion labels in between. Modes switch between reacting to the text and mirroring it, per-keystroke or latest-only requests, and spring-damped or raw motion; an instrument panel shows every channel value and request ordering. A mock mode tests rendering without Jev calls. Different project from the already listed jev-face by imjungjuna.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yongzhouwangbowen/jev-face) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/yongzhouwangbowen/jev-face#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe key; usage is billed to your account. Checked 2026-12-07. |
| Jev evidence | [`src/server/jev.ts`](https://github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/src/server/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Wang bowen](https://github.com/yongzhouwangbowen). Independently curated. |
| Format | TypeScript web app (Next.js, Three.js via TalkingHead) |
| Platform and availability | Self-hosted web app (Next.js, runs locally in the browser). |
| Jev's role | Scores every facial action and head axis for each text revision; an uncertainty gate drops low-confidence channels. |
| Requirements | Node.js 20+ and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Developers and artists curious how far typed scores alone can drive an expressive avatar.
- Mismatch: emotion detection for real decisions; outputs are an experiment, not a validated classifier.

## How it works

`src/server/jev.ts` uses `TypeSafeClient` from `@typesafe-ai/sdk` (default model `jev-1.13.0`) to send `score` questions built in `src/server/questions.ts`; the API route `src/app/api/face/evaluate/route.ts` returns the frame to the browser. Integration evidence: [`src/server/jev.ts`](https://github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/src/server/jev.ts).

## Get started

Install, add your key to `.env.local` and start the dev server.

```sh
git clone https://github.com/yongzhouwangbowen/jev-face.git && cd jev-face
npm install
cp .env.example .env.local   # TYPESAFE_API_KEY=...
npm run dev                  # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture notes: [github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/docs/architecture.md](https://github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/docs/architecture.md)
- Third-party notices: [github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/THIRD_PARTY_NOTICES.md](https://github.com/yongzhouwangbowen/jev-face/blob/dcfc6ac09a2f927d542046f00bd1323abb385a5a/THIRD_PARTY_NOTICES.md)

## Limits and data handling

Every text revision you type goes to TypeSafe, which can mean many calls in strict mode. One bundled avatar is CC BY-NC 4.0 for non-commercial demonstration only (see THIRD_PARTY_NOTICES.md). UI partly in Chinese. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit dcfc6ac09a2f](https://github.com/yongzhouwangbowen/jev-face/tree/dcfc6ac09a2f927d542046f00bd1323abb385a5a). Inspected the README, the repository root (no licence file) and `src/server/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
