# Jev, with style by Quonfig (keep Jev questions, model and thresholds in config and feature flags instead of code)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Example repo for running Jev with its questions, model and thresholds in Quonfig config and feature flags instead of code, so they can change per customer or plan without a deploy. A keyless demo uses a local mock; set `TYPESAFE_API_KEY` for real Jev, and optionally a Quonfig key to read config live from Quonfig cloud.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/quonfig/jev-with-style) |
| Maintainer | [Quonfig](https://github.com/quonfig) (vendor example). Independently curated. |
| Format | TypeScript examples (Node.js, six steps from inline to live config) |
| Requirements | Node.js and npm. `TYPESAFE_API_KEY` for real Jev calls; `QUONFIG_BACKEND_SDK_KEY` only for the optional cloud mode. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Vendor example from Quonfig, a config and feature-flag product; the disk mode needs no account, and Quonfig cloud is optional. |
| Jev evidence | [`examples/6-live/triage.ts`](https://github.com/quonfig/jev-with-style/blob/fedb5781d9e2a88795db106e29fe99f16093171c/examples/6-live/triage.ts) at the pinned commit. |

## When to use

- Teams that want to tune Jev questions and thresholds per customer without redeploying.
- Mismatch: if you don't want a config-management dependency; the first example shows plain inline questions.

## How it works

`examples/6-live/triage.ts` reads a `jev-questions` schema and per-customer question sets from Quonfig (local files by default) and sends them to Jev with the official `@typesafe-ai/sdk`. Thresholds and a `jev.enabled` flag also live in config. Integration evidence: [`examples/6-live/triage.ts`](https://github.com/quonfig/jev-with-style/blob/fedb5781d9e2a88795db106e29fe99f16093171c/examples/6-live/triage.ts).

## Get started

Run the keyless demo, then add your TypeSafe key to use real Jev.

```sh
git clone https://github.com/quonfig/jev-with-style && cd jev-with-style
npm install
npm run demo                      # mock Jev, no keys
TYPESAFE_API_KEY=... npm run demo  # real Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Blog post: [quonfig.com/blog/plugging-in-jev-with-style](https://quonfig.com/blog/plugging-in-jev-with-style)
- Quonfig docs, Using Jev: [docs.quonfig.com/docs/how-tos/jev](https://docs.quonfig.com/docs/how-tos/jev)

## Limits and data handling

Vendor tutorial for Quonfig; the cloud mode needs a Quonfig account (pricing not checked). No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit fedb5781d9e2](https://github.com/quonfig/jev-with-style/tree/fedb5781d9e2a88795db106e29fe99f16093171c). Inspected the README, repository root (no LICENSE file) and `examples/6-live/triage.ts` at the pinned commit; the demo was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
