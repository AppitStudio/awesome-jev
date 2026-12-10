# decisions-testing by Meerav29 (can an email app trust Jev to archive mail on its own? 420 synthetic emails, repeat runs and calibration)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

An experimental lab from the maintainer of inbox-sweep testing whether an email-sorting app can let Jev (`jev-1.14.0`) archive mail unattended. It generates 420 synthetic emails across 31 kinds, runs them under four configurations, then repeats each email 10 times with tiny edits: 78.6% were handled acceptably in the default setup, 89% got the same outcome all 10 times, and 98.5% of 666 auto-archives at the chosen threshold were acceptable. Long bodies cut at 2,000 characters lost their key line, an input bug the follow-up fixed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Meerav29/decisions-testing) |
| Maintainer | [Meerav29](https://github.com/Meerav29). Independently curated. |
| Format | TypeScript scripts + saved JSONL results |
| Requirements | Node.js and a TypeSafe key in `.env` for live runs (about 2,000 Jev calls); `npm run analyze` works offline on the saved answers. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/server/jev/client.ts`](https://github.com/Meerav29/decisions-testing/blob/d579248d239328a7bd37d5cb131998f7139ac15e/src/server/jev/client.ts) at the pinned commit. |

## When to use

- Builders of email or inbox automation deciding which Jev confidence threshold is safe to act on.
- Mismatch: real-mail accuracy; every email is synthetic and the expected outcomes have not been audited by a person.

## How it works

`src/server/jev/client.ts` is a snapshot of inbox-sweep's Jev client: it calls `systemOne` through the TypeSafe SDK with the email as state and noul/choice questions; `scripts/eval-matrix.ts` and `scripts/stability.ts` drive the runs. Integration evidence: [`src/server/jev/client.ts`](https://github.com/Meerav29/decisions-testing/blob/d579248d239328a7bd37d5cb131998f7139ac15e/src/server/jev/client.ts).

## Get started

Install, add a key, rebuild the corpus and run, or analyze the saved results offline.

```sh
git clone https://github.com/Meerav29/decisions-testing
cd decisions-testing && npm install
npm run analyze   # offline on scripts/results/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Findings: [github.com/Meerav29/decisions-testing/blob/d579248d239328a7bd37d5cb131998f7139ac15e/README.md](https://github.com/Meerav29/decisions-testing/blob/d579248d239328a7bd37d5cb131998f7139ac15e/README.md)
- Related listing: [inbox-sweep](inbox-sweep.md), the app these tests come from

## Limits and data handling

Synthetic emails only; one model version; labels not human-audited. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit d579248d2393](https://github.com/Meerav29/decisions-testing/tree/d579248d239328a7bd37d5cb131998f7139ac15e). Inspected the README, the repository root (no licence file) and `src/server/jev/client.ts` at the pinned commit; the experiments were not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
