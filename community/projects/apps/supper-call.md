# Supper Call by N DIVIJ (evening phone call for an older adult living alone; label rules and Jev decide when to phone the family)

[All projects](../README.md) · [Web apps](README.md#web-apps)

One Fly.io Sprite that phones an older adult every evening, asks what she ate and took, checks her answers word for word against the food warnings on her own medicine labels, and phones her family only when it matters. Code applies the label rules and Jev answers typed questions about the transcript (ordinary day, worry, label warning, emergency); Pinecone keeps a week of diet checkpoints and Ollama reads each call. The author's 36 scored evenings (in EVAL.md) include one missed emergency, which is written up. Not a medical device. Built for Fly.io Hacksgiving.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/N-45div/SupperCall) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://supper-call-app-b62uc.sprites.app/demo) |
| Pricing and access | Free MIT source and a no-login web demo; running it needs your own Fly.io Sprite and provider connectors (TypeSafe, Pinecone, Apify, Ollama, ElevenLabs, Pushover) and phone calling. Checked 2026-11-30. |
| Jev evidence | [`src/gate.js`](https://github.com/N-45div/SupperCall/blob/71574e4e5aec40e161086bf04b2a35b5623f6a47/src/gate.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/godlovesu_n/status/2127310255122223437)). |
| Maintainer | [N DIVIJ](https://github.com/N-45div). Independently curated. |
| Format | Node.js app for Fly.io Sprites |
| Platform and availability | Web app and phone agent on a Fly.io Sprite; any phone, no app needed. |
| Jev's role | Jev classifies each call's transcript against the label findings; code decides who is phoned. |
| Requirements | A Fly.io Sprite with Sprites connectors (TypeSafe, Pinecone, Apify, Ollama, ElevenLabs, Pushover) and a phone-calling setup. |
| License | [MIT](https://github.com/N-45div/SupperCall/blob/71574e4e5aec40e161086bf04b2a35b5623f6a47/LICENSE) |

## When to use

- Families or carers prototyping a light daily check-in for someone living alone.
- Mismatch: medical monitoring or emergency services.

## How it works

`src/gate.js` posts the transcript and label findings to TypeSafe's `/v1/systemone` with `jev-latest` and combines the answers with the label rules. Integration evidence: [`src/gate.js`](https://github.com/N-45div/SupperCall/blob/71574e4e5aec40e161086bf04b2a35b5623f6a47/src/gate.js).

## Get started

Try the no-login demo, or install and run the tests and server locally.

```sh
git clone https://github.com/N-45div/SupperCall && cd SupperCall
npm install && npm test
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Scored evenings: [github.com/N-45div/SupperCall/blob/main/EVAL.md](https://github.com/N-45div/SupperCall/blob/main/EVAL.md)
- Live demo: [supper-call-app-b62uc.sprites.app/demo](https://supper-call-app-b62uc.sprites.app/demo)

## Limits and data handling

Call transcripts, medicine labels and notes go to TypeSafe, Ollama, Pinecone and ElevenLabs. Single-author evaluation on 36 evenings.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 71574e4e5aec](https://github.com/N-45div/SupperCall/tree/71574e4e5aec40e161086bf04b2a35b5623f6a47). Inspected the README, LICENSE and `src/gate.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
