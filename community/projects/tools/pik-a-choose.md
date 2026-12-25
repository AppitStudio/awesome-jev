# Pik-a-Choose

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Proof of concept that routes a request to the least expensive eligible model, using a System One classifier, local Laya by default or hosted TypeSafe Jev, to rate task difficulty.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tyou0/pik-a-choose) |
| Maintainer | [tyou0](https://github.com/tyou0). Independently curated. |
| Format | Python portal, policy and Go plugin (Apache-2.0) |
| Requirements | Python; local Laya on CPU, or `PICKACHU_JEV_API_KEY` for hosted Jev. |
| License | [Apache-2.0](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`app.py`](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/app.py) at the pinned commit. |

## When to use

- You want to study whether a small decision model can tell when a task needs a stronger model.
- You want model routing that keeps classification local, with Jev as a hosted alternative.

## How it works

The System 1 classifier rates a task's difficulty through the System One protocol, and a Python policy picks the cheapest eligible model that meets the threshold. `SYSTEM_MODEL` selects local `laya`, hosted `jev-latest` or a pinned `jev-1.x` at `https://api.typesafe.ai/v1/systemone`, or another OpenAI-compatible model ID. Integration evidence: [`app.py`](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/app.py).

## Get started

Follow the README install options, including the offline policy walkthrough in `docs/providers.md`. Hosted Jev receives each prompt. Not run on the review host.

## Examples and demos

- Portal and providers: [github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/app.py](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/app.py)
- Providers: [github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/docs/providers.md](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/docs/providers.md)
- Project README: [github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/README.md](https://github.com/tyou0/pik-a-choose/blob/d04c75d4a018857a38a2ee695bc4f6ab039962d0/README.md)

## Limits and data handling

Proof of concept. The default classifier is local Laya, so Jev is optional. The README reports that Laya sorted only 16 of 33 prompts into three difficulty levels.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit d04c75d4a018](https://github.com/tyou0/pik-a-choose/tree/d04c75d4a018857a38a2ee695bc4f6ab039962d0). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
