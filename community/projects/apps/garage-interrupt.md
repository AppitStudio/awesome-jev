# Garage Interrupt by Greg Jones (showcase site where Jev decides which NHTSA recalls, investigations and complaints matter to one specific vehicle)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Public showcase for Jev as an attention filter. NHTSA publishes a constant stream of manufacturer communications, recalls, investigations and owner complaints; for each of sixteen fictional vehicle profiles, Jev gets the vehicle state, one notice and five typed questions, and code maps the probabilities to Ignored, Worth knowing or Interrupt. Decisions are cached per vehicle-notice-contract hash, so the static site serves without any Jev calls, and a release gate refuses to build if a pair has no decision or a notice's text changed. It does not diagnose vehicles or write explanations.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gregjonesio/garage-interrupt) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://garageinterrupt.gregjones.io) |
| Pricing and access | Free hosted site; rebuilding decisions needs your own TypeSafe key. Checked 2026-12-02. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/gregjonesio/garage-interrupt/blob/5fc3f2a53c4f44f76783ea31a1dc3ab931c4a062/src/lib/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Greg Jones](https://github.com/gregjonesio). Independently curated. |
| Format | Next.js static site (TypeScript) |
| Platform and availability | Hosted static site; also builds locally with Node.js. |
| Jev's role | Answers five typed attention questions for every vehicle and NHTSA notice pair; code turns them into the verdict. |
| Requirements | Node.js; a TypeSafe API key only to regenerate decisions. |
| License | [MIT](https://github.com/gregjonesio/garage-interrupt/blob/5fc3f2a53c4f44f76783ea31a1dc3ab931c4a062/LICENSE) |

## When to use

- Builders looking for a clean state-plus-event-to-attention pattern with cached, verifiable decisions.
- Mismatch: owners of real vehicles; the vehicle profiles are fictional.

## How it works

`src/lib/jev.ts` posts the vehicle state, the notice and the five questions to `https://api.typesafe.ai/v1/systemone` with a pinned model, and rejects answers from any other model. Integration evidence: [`src/lib/jev.ts`](https://github.com/gregjonesio/garage-interrupt/blob/5fc3f2a53c4f44f76783ea31a1dc3ab931c4a062/src/lib/jev.ts).

## Get started

Browse the hosted site, or build it from the committed data without a key.

```sh
git clone https://github.com/gregjonesio/garage-interrupt && cd garage-interrupt
npm install && npm run dev
npm run check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live site: [garageinterrupt.gregjones.io](https://garageinterrupt.gregjones.io)

## Limits and data handling

Vehicle profiles are fictional and the site shows a fixed date window of NHTSA data. Not vehicle-safety advice.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 5fc3f2a53c4f](https://github.com/gregjonesio/garage-interrupt/tree/5fc3f2a53c4f44f76783ea31a1dc3ab931c4a062). Inspected the README, LICENSE and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
