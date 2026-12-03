# decision-gate by Zach Landes (rate limits, spend ceilings and an answer cache for Node code that calls Jev in a loop)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

npm package that becomes the one place your Node code sends Jev requests through. It waits for room under the account's rate limit, pauses every caller together on a 429, checks each request against a daily spend ceiling for your key and a per-run cap, sends it with TypeSafe's own SDK and records the cost. An answer cache keyed on the question wording skips questions already answered, and it never stores request text. Pre-1.0 and unofficial; a Vercel AI Gateway provider is also included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zachlandes/decision-gate) |
| Maintainer | [Zach Landes (zachlandes)](https://github.com/zachlandes). Independently curated. |
| Format | Node.js library (npm `decision-gate`) |
| Requirements | Node.js 22+; a TypeSafe API key (or a Vercel AI Gateway key). |
| License | [Apache-2.0](https://github.com/zachlandes/decision-gate/blob/8e574b42a0a66fd6c076b387fdcabbcc94458e61/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/providers/typesafe.mjs`](https://github.com/zachlandes/decision-gate/blob/8e574b42a0a66fd6c076b387fdcabbcc94458e61/lib/providers/typesafe.mjs) at the pinned commit. |

## When to use

- Batch jobs that ask Jev the same kind of question many times and need to stay under rate and budget limits.
- Mismatch: single interactive calls, or Python code; it is a Node library.

## How it works

`lib/providers/typesafe.mjs` sends each gated request to Jev through the TypeSafe SDK (`/v1/systemone`); `lib/index.mjs` wraps it with `openJev()`, the shared limiter, the spend ledger and the cache. Integration evidence: [`lib/providers/typesafe.mjs`](https://github.com/zachlandes/decision-gate/blob/8e574b42a0a66fd6c076b387fdcabbcc94458e61/lib/providers/typesafe.mjs).

## Get started

Install from npm, set your key and route calls through `openJev()`.

```sh
npm install decision-gate
export TYPESAFE_API_KEY=...
# import { openJev } from "decision-gate"; const jev = openJev({ tool: "job-screen" });
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README quick start: [github.com/zachlandes/decision-gate#readme](https://github.com/zachlandes/decision-gate#readme)
- npm: [www.npmjs.com/package/decision-gate](https://www.npmjs.com/package/decision-gate)

## Limits and data handling

Questions and state still go to TypeSafe (or the gateway); only answers and costs are kept locally. Spend figures are the package's own estimate. Pre-1.0, so the interface may change.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 8e574b42a0a6](https://github.com/zachlandes/decision-gate/tree/8e574b42a0a66fd6c076b387fdcabbcc94458e61). Inspected the README, LICENSE and `lib/providers/typesafe.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
