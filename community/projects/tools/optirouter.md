# OptiRouter

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Weighted feature router for OpenRouter that sends the eligible model pool and your feature weights to a decision model (default `typesafe/jev-1.13`) and proxies to the pick.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jmindek/OptiRouter) |
| Maintainer | [jmindek](https://github.com/jmindek). Independently curated. |
| Format | Python proxy router for OpenRouter (MIT) |
| Requirements | Python, `OPENROUTER_API_KEY`, and a decision-model key (`ROUTER_API_KEY`). |
| License | [MIT](https://github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/router.py`](https://github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/src/router.py) at the pinned commit. |

## When to use

- You use OpenRouter and want per-request model selection weighted by cost, speed or capability preferences.
- You want the decision model to be pluggable, from hosted Jev to a local server.

## How it works

Derives hard requirements from the transcript, filters candidates, calls the OpenRouter Decisions API (`POST /api/alpha/decisions`) in `src/router.py`, then forwards with streaming and rate limiting. Integration evidence: [`src/router.py`](https://github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/src/router.py).

## Get started

Install the Python dependencies, set the OpenRouter and decision-model keys, and run the proxy.

```sh
git clone https://github.com/jmindek/OptiRouter.git
cd OptiRouter
# see README for env vars (OPENROUTER_API_KEY, ROUTER_MODEL, ROUTER_API_KEY)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/src/router.py](https://github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/src/router.py)
- Project README: [github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/README.md](https://github.com/jmindek/OptiRouter/blob/5113f6f9bff4e97f916c871b1accf1007730b4d8/README.md)

## Limits and data handling

Uses OpenRouter's alpha Decisions API, which may change. Requests are sent to OpenRouter and the decision model. The local-model mode was not reviewed.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 5113f6f9bff4](https://github.com/jmindek/OptiRouter/tree/5113f6f9bff4e97f916c871b1accf1007730b4d8). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
