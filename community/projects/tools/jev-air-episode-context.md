# Jev Air Episode Context by gbesse (explains a French air-pollution episode from regulatory measurements without recomputing official thresholds)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

French-language Node.js library and CLI that takes a prepared, sourced record of regulatory air-quality measurements (for example from the LCSQA Geod'air API) and returns a reviewable category such as coherent episode or review required. Official aggregations and thresholds stay in code, Jev handles the semantic comparison, and the demos use synthetic probabilities.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-air-episode-context) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Node.js library and CLI |
| Requirements | Node.js 22+; `TYPESAFE_API_KEY` for live checks. |
| License | [MIT](https://github.com/gbesse/jev-air-episode-context/blob/be197160a9a6821e6eec767744b61443326bd457/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/gbesse/jev-air-episode-context/blob/be197160a9a6821e6eec767744b61443326bd457/src/jev.mjs) at the pinned commit. |

## When to use

- Air-quality analysts or local agencies in France preparing a human review of whether an episode is consistent with the measurements.
- Mismatch: official alerts or health advice; the output only prepares a review.

## How it works

`src/jev.mjs` posts the sourced record to TypeSafe's System One API (`jev-1.13.0`) with a `choice` question; `src/index.mjs` applies the deterministic rules first (for example, no measurement means no Jev call). Integration evidence: [`src/jev.mjs`](https://github.com/gbesse/jev-air-episode-context/blob/be197160a9a6821e6eec767744b61443326bd457/src/jev.mjs).

## Get started

Run the offline demos, then a real sourced record.

```sh
git clone https://github.com/gbesse/jev-air-episode-context.git
cd jev-air-episode-context && npm install
npm run demo   # synthetic data, no network
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it decides: [github.com/gbesse/jev-air-episode-context/blob/be197160a9a6821e6eec767744b61443326bd457/docs/how-it-decides.md](https://github.com/gbesse/jev-air-episode-context/blob/be197160a9a6821e6eec767744b61443326bd457/docs/how-it-decides.md)

## Limits and data handling

Measurement records go to TypeSafe. The demos use synthetic probabilities and do not measure Jev quality.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit be197160a9a6](https://github.com/gbesse/jev-air-episode-context/tree/be197160a9a6821e6eec767744b61443326bd457). Inspected the README, LICENSE status and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. README in French. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
