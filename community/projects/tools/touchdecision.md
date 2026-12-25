# TouchDecision

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

TouchDesigner component that asks Jev typed questions about text or images and returns the answers as CHOP channels, without scripting.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RGB-club/TouchDecision) |
| Maintainer | [RGB-club](https://github.com/RGB-club). Independently curated. |
| Format | TouchDesigner `.tox` component (Python internals; MIT) |
| Requirements | TouchDesigner (built and tested with 2025.33550); a ChopChat key with a free daily allowance, or your own TypeSafe or OpenRouter account. |
| License | [MIT](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/decision_client.py`](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/src/decision_client.py) at the pinned commit. |

## When to use

- You build TouchDesigner visuals or installations and want typed AI judgments as numeric channels.
- You want yes/no, choice, score or box answers from Jev without writing Python.

## How it works

You type questions into the component parameters. TouchDecision sends them as one System One request on a background thread (`src/decision_client.py` posts to the TypeSafe, OpenRouter or ChopChat endpoint) and writes probabilities, option indexes, levels and box coordinates into CHOP channels that can drive Switch, Logic, Lag or Filter CHOPs. Integration evidence: [`src/decision_client.py`](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/src/decision_client.py).

## Get started

Download `TouchDecision.tox` from the [latest release](https://github.com/RGB-club/TouchDecision/releases/latest) and drag it into your network, then add a provider key on the component. Live requests send your text or frames to the chosen provider. Not run on the review host.

## Examples and demos

- Decision client: [github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/src/decision_client.py](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/src/decision_client.py)
- Providers: [github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/docs/providers.md](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/docs/providers.md)
- Example setups: [github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/examples](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/examples)
- Project README: [github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/README.md](https://github.com/RGB-club/TouchDecision/blob/c492dc8f25f425e4b7d84813f93d961c67de26a0/README.md)

## Limits and data handling

ChopChat relays requests to TypeSafe with its own key and gives a free daily allowance (currently 250 requests). Jev is meant for decisions every few seconds, not per-frame tracking. Carried over from the 2026-12-24 pass, which prepared but did not ship this listing.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit c492dc8f25f4](https://github.com/RGB-club/TouchDecision/tree/c492dc8f25f425e4b7d84813f93d961c67de26a0). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
