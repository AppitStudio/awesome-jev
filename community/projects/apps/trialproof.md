# TrialProof by opaielsheikh (audits subscription-trial paywalls: Jev finds the disclosures and pixel maths measures them)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Next.js app that audits a subscription trial funnel from the ad copy, a paywall screenshot and the billing JSON. Jev answers `noul`, `choice`, `score` and `box` questions, such as whether the paywall matches the ad, what trial length was advertised and where the renewal terms sit; when a disclosure looks tiny or uncertain, code crops the region for a second look, then measures ink height and WCAG contrast and checks billing values exactly. It catches micro-print or missing renewal terms, hidden annual totals and bait-and-switch offers, and shows a trace of which inputs and rules produced each verdict. The maintainer's recorded run: 14/14 controlled cases matched with `jev-1.14.0` versus 13/14 for a GPT-6 Sol VLM baseline, and 17/21 matches with 4 escalations on real App Store screens.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/opaielsheikh/trialproof) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/opaielsheikh/trialproof#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. Live audits need your own TypeSafe API key (OpenRouter only to rerun the VLM baseline); usage is billed to your accounts. Checked 2026-12-08. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/opaielsheikh/trialproof/blob/e256b8450a8eab599d1f2f6f96935ef44f052bae/src/lib/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [opaielsheikh](https://github.com/opaielsheikh) (TrialProof contributors). Independently curated. |
| Format | Next.js web app (TypeScript) |
| Platform and availability | Local Next.js web app (Node 22.9+); the Benchmark Explorer works without keys. |
| Jev's role | Reads the screenshot and copy into typed answers and boxes; code makes the pass, block or escalate decision. |
| Requirements | Node.js 22.9 or newer; a TypeSafe API key for live uploads and fresh benchmarks. |
| License | [MIT](https://github.com/opaielsheikh/trialproof/blob/e256b8450a8eab599d1f2f6f96935ef44f052bae/LICENSE) |

## When to use

- Subscription app teams and reviewers checking whether trial paywalls disclose renewal terms clearly.
- Mismatch: legal sign-off; it flags evidence and escalates, it does not give compliance advice.

## How it works

`src/lib/jev.ts` calls `https://api.typesafe.ai` with the model pinned to `jev-1.14.0` (`src/lib/policy.ts`) and rejects responses from any other model; `src/lib/pipeline.ts` runs the two-pass crop, pixel measurements and policy rules. Integration evidence: [`src/lib/jev.ts`](https://github.com/opaielsheikh/trialproof/blob/e256b8450a8eab599d1f2f6f96935ef44f052bae/src/lib/jev.ts).

## Get started

Install and run it locally; recorded traces load without keys, and live audits need a TypeSafe key in `.env.local`.

```sh
git clone https://github.com/opaielsheikh/trialproof && cd trialproof
npm install && npm run dev       # http://localhost:3000, recorded traces
cp .env.example .env.local       # set TYPESAFE_API_KEY for live uploads
npm run smoke                    # 14 controlled cases against Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Recorded benchmark: [github.com/opaielsheikh/trialproof/blob/e256b8450a8eab599d1f2f6f96935ef44f052bae/src/data/benchmark-live.json](https://github.com/opaielsheikh/trialproof/blob/e256b8450a8eab599d1f2f6f96935ef44f052bae/src/data/benchmark-live.json)
- Screenshots: [github.com/opaielsheikh/trialproof/tree/e256b8450a8eab599d1f2f6f96935ef44f052bae/docs/screenshots](https://github.com/opaielsheikh/trialproof/tree/e256b8450a8eab599d1f2f6f96935ef44f052bae/docs/screenshots)

## Limits and data handling

Uploaded screenshots, ad copy and billing JSON go to TypeSafe. Benchmarks are the maintainer's own (14 controlled cases, 21 real screens), and the README notes live answers can vary between runs. Third-party App Store screenshots in the repo belong to their owners.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit e256b8450a8e](https://github.com/opaielsheikh/trialproof/tree/e256b8450a8eab599d1f2f6f96935ef44f052bae). Inspected the README, LICENSE and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
