# Ponlai

[All projects](../README.md) · [Web apps](README.md#web-apps)

Physically based browser render pipeline and game world on three.js and WebGPU, whose NPC minds use TypeSafe Jev as the decision model: Jev answers choice and yes/no questions about what an NPC perceives.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HuberyLL/ponlai) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [github.com/HuberyLL/ponlai](https://github.com/HuberyLL/ponlai) — source repository; run from source. |
| Pricing and access | Free source build. The technology is MIT; the game content in game/, including the NPC minds, is under PolyForm Noncommercial 1.0.0. Needs a TypeSafe key for live NPC decisions. Checked 2026-12-27. |
| Jev evidence | [game/npc/brain/Jev.ts](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/game/npc/brain/Jev.ts), [game/npc/brain/Brain.ts](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/game/npc/brain/Brain.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Discovered via X ([post](https://x.com/hubery_bu/status/2137054892800016732)). |
| Maintainer | [HuberyLL](https://github.com/HuberyLL). Independently curated. |
| Format | Browser game world and render pipeline (TypeScript) |
| Platform and availability | Browser with WebGPU; Node.js for development; NPC brains run where the keys are, in Node, never in the page. |
| Jev's role | game/npc/brain/Jev.ts is a small client that sends an NPC's decision request to `https://api.typesafe.ai/v1/systemone` with model jev-1.16.0 pinned, and Brain.ts uses the returned choices and noul probabilities to drive the NPC. |
| Requirements | Node.js, a WebGPU browser; a TypeSafe API key for Jev-driven NPCs. |
| License | [MIT + PolyForm Noncommercial 1.0.0](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/LICENSE) |

## When to use

- You want a browser game world whose NPCs make typed decisions with Jev.
- You want a WebGPU render pipeline with an NPC decision layer.

## How it works

NPCs perceive the world, and at each decision the brain asks Jev typed questions about the perceived state; language models handle other parts such as speech.

## Get started

See the README for running the pages and demos. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/README.md)
- LICENSE: [LICENSE](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/LICENSE)
- Jev integration: [game/npc/brain/Jev.ts](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/game/npc/brain/Jev.ts)
- Jev integration: [game/npc/brain/Brain.ts](https://github.com/HuberyLL/ponlai/blob/aeaeba832cb26a087a6255a15461988f708e4bf4/game/npc/brain/Brain.ts)

## Limits and data handling

Mixed licensing: do not treat the game content as open source. NPC decision state goes to TypeSafe, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit aeaeba832cb2](https://github.com/HuberyLL/ponlai/tree/aeaeba832cb26a087a6255a15461988f708e4bf4). Inspected the upstream README, LICENSE (MIT + PolyForm Noncommercial 1.0.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
