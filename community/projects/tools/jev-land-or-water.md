# Land or water? by Zach Walters (a world map drawn by asking Jev about every point on a grid)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Small web app that asks Jev "Is this location over land?" for every point on a latitude/longitude grid, given only the coordinate as text, and paints each answer as a pixel from blue (water) to green (land), so the map shows what the model learned about the globe. It follows henry's "How Does A Blind Model See The Earth?" and Sudhir Gajre's version of the test; the README says a first 4° map costs about 5 cents.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zachary-walters/jev-demo-land-or-water) |
| Maintainer | [Zach Walters (zachary-walters)](https://github.com/zachary-walters). Independently curated. |
| Format | Python web app (uv + just) |
| Requirements | uv and just; a Vercel AI Gateway API key with billing or credits. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/zachary-walters/jev-demo-land-or-water/blob/dff50b1bdeb77b83e051dbc79f92a9718d929bd2/jev.py) at the pinned commit. |

## When to use

- A visual way to probe what Jev knows about geography, or a small template for grid-style Jev probes.
- Mismatch: real geospatial work; it is a probe of the model, not a map source.

## How it works

`jev.py` is a minimal async client that sends one Noul question per grid point to `https://ai-gateway.vercel.sh/typesafe/v1/systemone` (model `typesafe-ai/jev`); `worldmap.py` and `app.py` draw and serve the map, and `store.py` caches answers. Integration evidence: [`jev.py`](https://github.com/zachary-walters/jev-demo-land-or-water/blob/dff50b1bdeb77b83e051dbc79f92a9718d929bd2/jev.py).

## Get started

Clone, add your Vercel AI Gateway key and start the app.

```sh
git clone https://github.com/zachary-walters/jev-demo-land-or-water && cd jev-demo-land-or-water
cp .env.example .env   # VERCEL_AI_GATEWAY_API_KEY
just up
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sample map: [github.com/zachary-walters/jev-demo-land-or-water/blob/main/docs/map.png](https://github.com/zachary-walters/jev-demo-land-or-water/blob/main/docs/map.png)

## Limits and data handling

Coordinates go to Vercel AI Gateway and TypeSafe; every map makes paid calls. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit dff50b1bdeb7](https://github.com/zachary-walters/jev-demo-land-or-water/tree/dff50b1bdeb77b83e051dbc79f92a9718d929bd2). Inspected the README, licence status (no licence file) and `jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
