# Jev Driver by Reinhard Zach (a browser driving game where Jev decides whether to stop, slow down or keep going for images you drop on the road)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Can Jev drive a car? You drag photos of pedestrians, obstacles or traffic signs onto a road, a Florence-2 vision model in your browser captions each one, and a Cloudflare Worker asks Jev for a driving action such as stop, slow down, wait for green or change speed; code handles movement, braking and timers with no rule table overriding Jev. In the maintainer's tuning run Jev matched the reference action in 151 of 156 scored scenarios with a median call time of about 330 ms. A public demo runs at drive.mrza.ch.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/reinhard-z/vision-jev) |
| Maintainer | [Reinhard Zach](https://github.com/reinhard-z). Independently curated. |
| Format | Web game (Vite + TypeScript) with a Cloudflare Worker backend |
| Requirements | A browser with WebGPU for the demo (CPU fallback is slower); to self-host, Node.js with pnpm and a Cloudflare account with Workers AI. |
| License | [MIT](https://github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`worker/src/jev.ts`](https://github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/worker/src/jev.ts) at the pinned commit. |

## When to use

- Builders who want a visual, real-time example of Jev making split-second choices from a vision caption.
- Mismatch: anything to do with real vehicles; this is a game and an experiment.

## How it works

`worker/src/jev.ts` is the only place that talks to Jev: it sends the caption and the object's location to `typesafe/jev` on Cloudflare Workers AI as choice and yes/no questions and returns typed answers with probabilities for the Thoughts panel. Integration evidence: [`worker/src/jev.ts`](https://github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/worker/src/jev.ts).

## Get started

Play the hosted demo, or clone and run it locally (see `docs/deployment.md`).

```sh
git clone https://github.com/reinhard-z/vision-jev.git
cd vision-jev
pnpm install
pnpm dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [drive.mrza.ch](https://drive.mrza.ch)
- How Jev is called: [github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/docs/jev.md](https://github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/docs/jev.md)
- Deployment guide: [github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/docs/deployment.md](https://github.com/reinhard-z/vision-jev/blob/196550e263e21a52ff33b6e26a9e8f6ee593f314/docs/deployment.md)

## Limits and data handling

Images stay in the browser; only the caption and location are sent to the Worker and Jev. The first visit downloads about 357 MB of vision-model weights. Accuracy and latency figures are the maintainer's tuning run, and Jev does get some calls wrong.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 196550e263e2](https://github.com/reinhard-z/vision-jev/tree/196550e263e21a52ff33b6e26a9e8f6ee593f314). Inspected the README, LICENSE and `worker/src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
