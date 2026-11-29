# Probate by Harsh Bhanushali (Hacksgiving email agents that die every night; a court with a Jev judge decides what the next generation inherits)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 project: a family of email agents on Fly.io Sprites where each generation works an AgentMail inbox, writes a will and is deleted with its Sprite; a two-layer court then tries every memory in the will (plain code checks, then a typed yes/no judge) and convicted tricks become "instincts" the next generation is born with. Jev is the designed layer-2 judge, but the author states the published runs used a labelled Claude Haiku fallback because Jev credits were not available, so nothing in the results measures Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/harshbhx/probate) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://probate-courthouse-bonez.sprites.app) |
| Pricing and access | Free read-only public demo; self-hosting is free source (MIT) on your own Fly.io Sprites with AgentMail and TypeSafe connectors. Checked 2026-11-29. |
| Jev evidence | [`services/core/probate/adapters/jev.py`](https://github.com/harshbhx/probate/blob/5a8b759f04785ddfc532f5b04b3288b8db5023a6/services/core/probate/adapters/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Harsh Bhanushali](https://github.com/harshbhx). Independently curated. |
| Format | Python services + TypeScript web apps (monorepo) |
| Platform and availability | Web courthouse and docs site; agents run on Fly.io Sprites. |
| Jev's role | Jev is the layer-2 judge when connected (fail-closed); the published runs used a labelled LLM fallback instead. |
| Requirements | Fly.io Sprites with AgentMail and TypeSafe connectors; Python and Node.js to build. |
| License | [MIT](https://github.com/harshbhx/probate/blob/5a8b759f04785ddfc532f5b04b3288b8db5023a6/LICENSE) |

## When to use

- Developers studying memory hygiene and prompt-injection defence for long-lived agents.
- Mismatch: evidence about Jev's accuracy; the published runs did not use Jev.

## How it works

`services/core/probate/adapters/jev.py` posts will items as typed questions to `{TYPESAFE_BASE_URL}/v1/systemone` (`jev-latest`) through the Sprites connector and treats partial answers as an outage, so the item is held rather than approved. Integration evidence: [`services/core/probate/adapters/jev.py`](https://github.com/harshbhx/probate/blob/5a8b759f04785ddfc532f5b04b3288b8db5023a6/services/core/probate/adapters/jev.py).

## Get started

Browse the read-only demo, or follow the runbook to deploy your own courthouse.

```sh
git clone https://github.com/harshbhx/probate && cd probate
# see docs/13-RUNBOOK.md to deploy the Courthouse to Fly.io Sprites
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live courthouse: [probate-courthouse-bonez.sprites.app](https://probate-courthouse-bonez.sprites.app)
- Court spec: [github.com/harshbhx/probate/blob/main/docs/02-COURT-SPEC.md](https://github.com/harshbhx/probate/blob/main/docs/02-COURT-SPEC.md)

## Limits and data handling

Test emails come from the author's own attack suite; part of the history shown is labelled simulated. Will items go to TypeSafe when Jev is connected.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 5a8b759f0478](https://github.com/harshbhx/probate/tree/5a8b759f04785ddfc532f5b04b3288b8db5023a6). Inspected the README, LICENSE and `services/core/probate/adapters/jev.py` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
