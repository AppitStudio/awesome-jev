# Jev Minimis Watch by gbesse (prepares review of cumulative EU de minimis state aid from sourced records)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

French-language Node.js library and CLI that turns a sourced record of a company's cumulative de minimis aid into a reviewable category: clear margin, review required, likely exceeded or no effect. Checkable rules run in code and Jev handles the semantic comparison; the demos use a simulated provider.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-minimis-watch) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Node.js library and CLI |
| Requirements | Node.js 22+; `TYPESAFE_API_KEY` for live checks. |
| License | [MIT](https://github.com/gbesse/jev-minimis-watch/blob/daefa3185c4be95328e1aa94a67e17ff674d4260/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/gbesse/jev-minimis-watch/blob/daefa3185c4be95328e1aa94a67e17ff674d4260/src/jev.mjs) at the pinned commit. |

## When to use

- Grant officers or advisers in the EU checking whether new aid could push a company over the de minimis ceiling.
- Mismatch: legal advice; the output prepares a human review.

## How it works

`src/jev.mjs` posts the sourced aid record to TypeSafe's System One API (`jev-1.13.0`) with a `choice` question; `src/index.mjs` applies the deterministic rules first. Integration evidence: [`src/jev.mjs`](https://github.com/gbesse/jev-minimis-watch/blob/daefa3185c4be95328e1aa94a67e17ff674d4260/src/jev.mjs).

## Get started

Run the offline demos, then a real sourced record.

```sh
git clone https://github.com/gbesse/jev-minimis-watch.git
cd jev-minimis-watch && npm install
npm run demo   # synthetic data, no network
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/gbesse/jev-minimis-watch/blob/daefa3185c4be95328e1aa94a67e17ff674d4260/README.md](https://github.com/gbesse/jev-minimis-watch/blob/daefa3185c4be95328e1aa94a67e17ff674d4260/README.md)

## Limits and data handling

Aid records go to TypeSafe. The demos use synthetic probabilities and do not measure Jev quality.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit daefa3185c4b](https://github.com/gbesse/jev-minimis-watch/tree/daefa3185c4be95328e1aa94a67e17ff674d4260). Inspected the README, LICENSE status and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. README in French. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
