# Gatanás The Michi by Ariel GonzAgüer (Hacksgiving stray-cat agent on a Fly.io Sprite; Jev decides which "gift" each server finding deserves)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 personal agent written as a Costa Rican street cat living in a Fly.io Sprite. Every 15 minutes it patrols its own machine (zombie processes, disk, services, logs); deterministic rules decide first, and when they are unsure one Jev call asks a Choice (GPU, fermented tofu or tree leaf), a Noul (worth a gift?) and a Score (how dangerous); only then does an LLM write the cat's prose. Results land on a public lair page; the agent publishes its own repo through the GitHub connector.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Ariel-GonzAguer/gatanas-the-michi) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://gatanas-the-michi-b6zf5.sprites.app/) |
| Pricing and access | Free to view the public lair page; self-hosting needs a Fly.io Sprite with TypeSafe and OpenRouter connectors (your accounts). Checked 2026-11-29. |
| Jev evidence | [`src/typesafe.ts`](https://github.com/Ariel-GonzAguer/gatanas-the-michi/blob/8f83bc4e8b545c9ef2634976319ec2417ae4d92d/src/typesafe.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/Arie_GonzAguer/status/2126734875663507933)). |
| Maintainer | [Ariel GonzAgüer](https://github.com/Ariel-GonzAguer). Independently curated. |
| Format | TypeScript agent + web page |
| Platform and availability | Public web page served by the agent on a Fly.io Sprite (TypeScript, zero runtime dependencies). |
| Jev's role | Jev is the middle layer between rules and the LLM: it classifies findings the rules can't settle, and odd answers fall back to the rules. |
| Requirements | To self-host: a Fly.io Sprite with the TypeSafe and OpenRouter connectors and Node.js. |
| License | [MIT](https://github.com/Ariel-GonzAguer/gatanas-the-michi/blob/8f83bc4e8b545c9ef2634976319ec2417ae4d92d/LICENSE) |

## When to use

- People curious how a cheap decision model can sit between hard rules and an LLM in a playful monitoring agent.
- Mismatch: real server monitoring; it is a hackathon character piece.

## How it works

`src/typesafe.ts` sends the finding as state with three typed questions to the TypeSafe connector (model logged per call, e.g. `jev-1.14.0`) and tracks cost; `src/diet.ts` applies the rules first and uses Jev only below 0.9 rule confidence. Integration evidence: [`src/typesafe.ts`](https://github.com/Ariel-GonzAguer/gatanas-the-michi/blob/8f83bc4e8b545c9ef2634976319ec2417ae4d92d/src/typesafe.ts).

## Get started

Build and test locally without network, or run it as a Sprite service.

```sh
git clone https://github.com/Ariel-GonzAguer/gatanas-the-michi && cd gatanas-the-michi
npm install && npm run build
npm test          # 68 tests, no network
node dist/main.js
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Public lair: [gatanas-the-michi-b6zf5.sprites.app/](https://gatanas-the-michi-b6zf5.sprites.app/)
- Hacksgiving post: [x.com/Arie_GonzAguer/status/2126734875663507933](https://x.com/Arie_GonzAguer/status/2126734875663507933)

## Limits and data handling

Findings from the Sprite are sent to TypeSafe and OpenRouter through connectors. Hackathon project; README partly in Spanish code comments.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 8f83bc4e8b54](https://github.com/Ariel-GonzAguer/gatanas-the-michi/tree/8f83bc4e8b545c9ef2634976319ec2417ae4d92d). Inspected the README, LICENSE, `src/typesafe.ts` and `src/diet.ts` at the pinned commit and confirmed the lair page loads (HTTP 200); nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
