# Seagulled: Todd on Sprites by FLUJO (Hacksgiving manager agent that hires fresh Fly.io Sprites as workers; Jev rules on their work)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 personal agent with a blunt manager's personality: give Todd a goal and he asks an HR Sprite for workers, each a brand-new Linux Sprite that actually writes and runs the files. Todd reads what they did, Jev gives a typed verdict on the work, the result is filed in Box, Todd remembers it in Pinecone, and every worker Sprite is deleted at the end. All services go through Fly connectors so no API key lives on any Sprite.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/flujo-app/seagulled-sprites) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/flujo-app/seagulled-sprites#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source (MIT); runs on your own Fly.io Sprites (Free plan works) with Gemini or Ollama, TypeSafe, Pinecone and Box connectors. Checked 2026-11-29. |
| Jev evidence | [`lib/jev.mjs`](https://github.com/flujo-app/seagulled-sprites/blob/88e876f0991023d7b14fdf4d52a1589a5ecb98db/lib/jev.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [FLUJO](https://github.com/flujo-app). Independently curated. |
| Format | Node.js agent |
| Platform and availability | Web UI on a private Fly.io Sprite; optional Slack. |
| Jev's role | Jev gives the typed verdict on each worker's output; Gemini or Ollama does the planning. |
| Requirements | Fly.io Sprites with TypeSafe, Gemini or Ollama, Pinecone and Box connectors. |
| License | [MIT](https://github.com/flujo-app/seagulled-sprites/blob/88e876f0991023d7b14fdf4d52a1589a5ecb98db/LICENSE) |

## When to use

- Developers exploring disposable worker machines with an evidence-based judge.
- Mismatch: long-running jobs; workers are deleted after each goal.

## How it works

`lib/jev.mjs` posts the worker's evidence to `/v1/systemone` through the TypeSafe connector (`TODD_JEV_MODEL`, default `jev-latest`) and returns typed verdicts. Integration evidence: [`lib/jev.mjs`](https://github.com/flujo-app/seagulled-sprites/blob/88e876f0991023d7b14fdf4d52a1589a5ecb98db/lib/jev.mjs).

## Get started

Deploy Todd and HR to your own Sprites (see the README).

```sh
git clone https://github.com/flujo-app/seagulled-sprites && cd seagulled-sprites
# see README to create the todd-boss and todd-hr Sprites
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/flujo-app/seagulled-sprites#how-it-works](https://github.com/flujo-app/seagulled-sprites#how-it-works)

## Limits and data handling

Worker output goes to TypeSafe for verdicts and to the chosen planning model. Hackathon project.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 88e876f09910](https://github.com/flujo-app/seagulled-sprites/tree/88e876f0991023d7b14fdf4d52a1589a5ecb98db). Inspected the README, LICENSE and `lib/jev.mjs` at the pinned commit; nothing was run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
