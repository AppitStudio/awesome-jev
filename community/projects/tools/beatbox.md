# BEATBOX

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Browser instrument that turns monophonic beatboxing into editable drum MIDI, using a local acoustic model plus Jev for ride/crash/aux suggestions, fallback classification and a text-to-groove generator.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/g-h-miles/beatbox) |
| Maintainer | [g-h-miles](https://github.com/g-h-miles). Independently curated. |
| Format | Cloudflare Worker web app (MIT) |
| Requirements | Node 22+, Wrangler and a TypeSafe key. |
| License | [MIT](https://github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`worker/generate.ts`](https://github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/worker/generate.ts) at the pinned commit. |

## When to use

- You want to see Jev used for audio-adjacent classification where only acoustic measurements, not audio, are sent.
- You want a worked example of a Worker that proxies Jev and keeps the key out of browser assets.

## How it works

The Worker calls `https://api.typesafe.ai/v1/systemone` (`worker/index.ts`, `worker/generate.ts`) to classify sounds and to compose groove positions one at a time; the key stays server-side. The README says recognition is experimental and the beat-maker moved to a separate Jevbox repository. Integration evidence: [`worker/generate.ts`](https://github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/worker/generate.ts).

## Get started

Install, copy `.dev.vars.example` to `.dev.vars` with your key, and run the local preview.

```sh
git clone https://github.com/g-h-miles/beatbox.git
cd beatbox
make install
make preview
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/worker/generate.ts](https://github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/worker/generate.ts)
- Project README: [github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/README.md](https://github.com/g-h-miles/beatbox/blob/a8175c044a5165edc2e48e61be51df98be0f5782/README.md)

## Limits and data handling

README states acoustic measurements, not audio, go to TypeSafe. Recognition accuracy is modest and self-reported; live calls are billed by TypeSafe.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit a8175c044a51](https://github.com/g-h-miles/beatbox/tree/a8175c044a5165edc2e48e61be51df98be0f5782). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
