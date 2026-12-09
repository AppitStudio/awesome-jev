# Greyhawk Sound Classifier by Philip Niewold (a small Node.js service where Jev picks the attack or spell sound pool for Foundry VTT actions)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A dependency-free Node.js API for the Greyhawk Attack Sounds module for Foundry VTT 14 and D&D 5e. When a weapon attack or spell is used for the first time, the service sends its name, type and description to Jev as one choice question and gets back a sound pool ID from the catalog (or `silent`) with a confidence; the module then plays a random recording from that pool. Decisions are cached by hashed request, rate limited (40 uncached calls a minute, 2,000 a day) and can be overridden or reclassified by the GM.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Merdaneth/greyhawk-sound-classifier) |
| Maintainer | [Philip Niewold (Merdaneth)](https://github.com/Merdaneth). Independently curated. |
| Format | Node.js HTTP service (PM2 + Nginx route) |
| Requirements | Node 22+ (24 supported), PM2, an Nginx HTTPS server block next to your Foundry server, the Greyhawk Attack Sounds module, and an OpenRouter key for `typesafe/jev-1.14`. |
| License | [MIT](https://github.com/Merdaneth/greyhawk-sound-classifier/blob/4671f98f0bab18e0595720340a5679c714b22bad/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`classifier.mjs`](https://github.com/Merdaneth/greyhawk-sound-classifier/blob/4671f98f0bab18e0595720340a5679c714b22bad/classifier.mjs) at the pinned commit. |

## When to use

- Foundry VTT game masters running Greyhawk Attack Sounds who want new attacks and spells matched to fitting sounds automatically.
- Mismatch: other VTTs or sound modules; custom pools must be added to the service catalog before Jev can choose them.

## How it works

`classifier.mjs` builds a single `choice` question whose options are the pool IDs in `catalog.json`, posts it to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, model `typesafe/jev-1.14`) and accepts only an allowed pool with a valid confidence. Integration evidence: [`classifier.mjs`](https://github.com/Merdaneth/greyhawk-sound-classifier/blob/4671f98f0bab18e0595720340a5679c714b22bad/classifier.mjs).

## Get started

Clone it next to your Foundry server, fill in `.env` (OpenRouter key, a random classifier token, your origin), start it under PM2 and include the Nginx snippet.

```sh
git clone https://github.com/Merdaneth/greyhawk-sound-classifier.git ~/greyhawk-sound-classifier
cd ~/greyhawk-sound-classifier
cp .env.example .env && chmod 600 .env
pm2 start ecosystem.config.cjs && pm2 save
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- API and setup: [github.com/Merdaneth/greyhawk-sound-classifier/blob/4671f98f0bab18e0595720340a5679c714b22bad/README.md](https://github.com/Merdaneth/greyhawk-sound-classifier/blob/4671f98f0bab18e0595720340a5679c714b22bad/README.md)
- Companion module: [github.com/Merdaneth/greyhawk-attack-sounds](https://github.com/Merdaneth/greyhawk-attack-sounds)

## Limits and data handling

Action names and descriptions are sent to OpenRouter and its provider; the persistent cache stores hashed requests and choices, not raw descriptions. The defaults (origin, port) are written for the author's own server and need editing. No sound recordings are distributed; the companion module's audio is supplied separately.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 4671f98f0bab](https://github.com/Merdaneth/greyhawk-sound-classifier/tree/4671f98f0bab18e0595720340a5679c714b22bad). Inspected the README, the MIT LICENSE, `classifier.mjs` and `catalog.json` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
