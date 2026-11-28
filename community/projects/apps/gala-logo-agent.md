# Gala by Frilly (logo-design agent: Gemini draws, Jev makes every pick and check, code owns the steps)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 web app that takes a person from a brief to a finished logo kit in five sign-off steps (discovery, type and form, concepts and stress test, color, kit), always offering three options. Gemini writes the words and draws the marks; Jev answers every question with a known set of answers: what a message asks for, which type classes fit, whether a draft passes its checks, how a mark holds up at 16 px or inverted, and whether a reply leaks the persona prompt. The kit has SVG, EPS and PNG lockups.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jfreyna/gala-logo-agent) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://gala.frillyconcierge.com) |
| Pricing and access | Free web app per its llms.txt; sign-in with a Frilly account (Google or email). Source is readable for Hacksgiving judging only; no other licence is granted. Checked 2026-11-29. |
| Jev evidence | [`engine/jev.ts`](https://github.com/jfreyna/gala-logo-agent/blob/27885cdd5a1fae0f538f9f91dc045a9d04b58d2f/engine/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Jorge Reyna](https://github.com/jfreyna) / Frilly. Independently curated. |
| Format | TypeScript web app |
| Platform and availability | Hosted web app on a Fly.io Sprite. |
| Jev's role | Jev makes every choice and check from a known set, including a prompt-leak guard; code fixes the order of steps so no model can skip one. |
| Requirements | A browser and a Frilly account. |
| License | [All rights reserved (source published for Hacksgiving review only)](https://github.com/jfreyna/gala-logo-agent/blob/27885cdd5a1fae0f538f9f91dc045a9d04b58d2f/LICENSE) |

## When to use

- Founders who want a guided logo kit with explicit checks at each step.
- Mismatch: reusing the code; the licence grants no rights beyond reading and running it to judge the entry.

## How it works

`engine/jev.ts` sends typed questions to the TypeSafe Sprites connector (`GALA_TYPESAFE_URL`, model `jev-latest`); `engine/steer.ts`, the stage checks and `engine/guard.ts` act on the answers. Integration evidence: [`engine/jev.ts`](https://github.com/jfreyna/gala-logo-agent/blob/27885cdd5a1fae0f538f9f91dc045a9d04b58d2f/engine/jev.ts).

## Get started

Open the hosted app and sign in; the source is for reading and judging only.

```sh
open https://gala.frillyconcierge.com
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video: [youtu.be/XZ4PGqv5Zyg](https://youtu.be/XZ4PGqv5Zyg)
- About: [gala.frillyconcierge.com/about](https://gala.frillyconcierge.com/about)

## Limits and data handling

Briefs and drafts are processed by Gemini and TypeSafe. The persona prompt is withheld; the README notes the prompt-leak check can miss paraphrases. All rights reserved.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 27885cdd5a1f](https://github.com/jfreyna/gala-logo-agent/tree/27885cdd5a1fae0f538f9f91dc045a9d04b58d2f). Inspected the README, LICENSE, `public/llms.txt` and `engine/jev.ts` at the pinned commit and confirmed the app loads (HTTP 200); not used on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
