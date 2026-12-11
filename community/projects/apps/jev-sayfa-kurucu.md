# Jev Sayfa Kurucu by Hakan (a Turkish landing-page builder where Jev picks a ready-made open-source component for each section to fit your content)

[All projects](../README.md) · [Web apps](README.md#web-apps)

You fill in a Turkish form with your site's content (brand, hero, features, steps, numbers, chart, pricing, FAQ, call to action, footer). Code measures the content (item counts, text lengths, images, whether chart labels are a time series), drops components that would break, and Jev picks one of 35 hand-picked HyperUI, Meraki UI and Charts.css candidates per section. The chosen components are filled with your text and the home page downloads as a single HTML file. Jev never writes text. Only the home page is built for now.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HakanKoco/jev-sayfa-kurucu) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/HakanKoco/jev-sayfa-kurucu#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-11. |
| Jev evidence | [`lib/jev-client.js`](https://github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/lib/jev-client.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Exception: the upstream offline test suite (`npm test`, mock Jev server, no keys) was run and passed. |
| Maintainer | [Hakan (HakanKoco)](https://github.com/HakanKoco). Independently curated. |
| Format | Node.js web app (vanilla JS front end, serverless API) |
| Platform and availability | Self-hosted web app (Node.js 20+, Vercel-style API routes); the README's hosted demo returned 404 on the review date. |
| Jev's role | For each section (menu, hero, features, chart, pricing, FAQ, call to action, footer) Jev answers a choice among the hand-picked candidates that survived the code's hard rules; low-confidence or invalid answers fall back to rules, and Gemini answers the same fixed-choice questions if Jev is unavailable. |
| Requirements | Node.js 20+; a TypeSafe API key (`JEV_API_KEY`), optionally a Gemini key as fallback. Without keys the selection falls back to rules. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Turkish-speaking makers who want a quick, single-file landing page assembled from open component libraries, with Jev choosing the layout per section.
- Mismatch: multi-page sites, English UI, or a hosted service (the advertised demo URL returned 404 when checked).

## How it works

`lib/jev-client.js` posts the measured content and per-section choice questions to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`, configurable); `lib/providers.js` makes Jev the default selector and Gemini the fallback. Integration evidence: [`lib/jev-client.js`](https://github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/lib/jev-client.js).

## Get started

Run the offline tests, then start the dev server with your key. On the review host `npm ci --ignore-scripts` and `npm test` passed with no keys (7 unit, 90 fill-in, 6 API tests, all against a mock Jev server).

```sh
git clone https://github.com/HakanKoco/jev-sayfa-kurucu.git && cd jev-sayfa-kurucu
npm ci && npm test
JEV_API_KEY=<key> npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Turkish; how it works, component pool): [github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/README.md](https://github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/README.md)
- Provider selection and fallback: [github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/lib/providers.js](https://github.com/HakanKoco/jev-sayfa-kurucu/blob/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/lib/providers.js)
- Tests: [github.com/HakanKoco/jev-sayfa-kurucu/tree/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/test](https://github.com/HakanKoco/jev-sayfa-kurucu/tree/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba/test)

## Limits and data handling

Your page content goes to TypeSafe (and to Google if the Gemini fallback runs). The README screenshot was taken against a mock Jev server. First commit 2026-12-11. No licence file, so the code and its vendored component picks carry no reuse grant from the author; the component libraries keep their own licences.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 8fd2c748b67f](https://github.com/HakanKoco/jev-sayfa-kurucu/tree/8fd2c748b67fb5c2bd993fd4c1193ada9774c0ba). Inspected the README, the repository root (no licence file), `lib/jev-client.js` and `lib/providers.js` at the pinned commit; `npm ci --ignore-scripts` and `npm test` ran offline with no keys and passed (mock Jev server). No live calls were made. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
