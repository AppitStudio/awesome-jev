# Jev NAF25 Review by gbesse (checks a French company's proposed NAF 2025 activity code against activity evidence and official notes)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

French-language Node.js library and CLI that compares a company's observed main activity, the future NAF 2025 code proposed in Sirene and the official NAF 2025 heading, and returns a fit hypothesis with an evidence level. Deterministic rules run in code; Jev handles the semantic comparison, and the demo uses a simulated provider with no key or network.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-naf25-review) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Node.js library and CLI |
| Requirements | Node.js 22+; `TYPESAFE_API_KEY` for live checks. |
| License | [MIT](https://github.com/gbesse/jev-naf25-review/blob/01e39c896face5cb7bcf19df75407452d3eeb6fd/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/gbesse/jev-naf25-review/blob/01e39c896face5cb7bcf19df75407452d3eeb6fd/src/jev.mjs) at the pinned commit. |

## When to use

- French accountants or data teams preparing for the NAF 2025 transition who want proposed codes flagged for review.
- Mismatch: an official classification; the output is a reviewable hypothesis.

## How it works

`src/jev.mjs` posts the activity evidence and the official heading to TypeSafe's System One API (`jev-1.13.0`) with a `choice` fit question and an evidence `score`; `src/portfolio.mjs` handles batch review. Integration evidence: [`src/jev.mjs`](https://github.com/gbesse/jev-naf25-review/blob/01e39c896face5cb7bcf19df75407452d3eeb6fd/src/jev.mjs).

## Get started

Run the offline demo, then point it at your own evidence.

```sh
git clone https://github.com/gbesse/jev-naf25-review.git
cd jev-naf25-review && npm install
npm run demo   # synthetic data, no network
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo: [github.com/gbesse/jev-naf25-review/blob/01e39c896face5cb7bcf19df75407452d3eeb6fd/examples/demo.mjs](https://github.com/gbesse/jev-naf25-review/blob/01e39c896face5cb7bcf19df75407452d3eeb6fd/examples/demo.mjs)

## Limits and data handling

Activity descriptions and code headings go to TypeSafe. The demo uses synthetic probabilities and does not measure Jev quality.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 01e39c896fac](https://github.com/gbesse/jev-naf25-review/tree/01e39c896face5cb7bcf19df75407452d3eeb6fd). Inspected the README, LICENSE status and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. README in French. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
