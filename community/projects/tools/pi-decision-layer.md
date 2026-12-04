# Pi Decision Layer by Faith Kirkham (a Pi coding-agent extension where Jev rates each tool call before it runs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An extension for the Pi coding agent that intercepts read, write, edit and bash calls, applies deterministic blocks for dangerous operations and protected paths, then asks Jev how risky the action is against the user's objective; low-risk actions pass, higher-risk ones go to the user and anything unevaluated fails closed. Built as an Agent Engineering class final, with a project report and empirical data.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GottahaveFaithK/pi-security-layer) |
| Maintainer | [Faith Kirkham (GottahaveFaithK)](https://github.com/GottahaveFaithK). Independently curated. |
| Format | TypeScript Pi extension |
| Requirements | Node.js, the Pi coding agent and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/client.ts`](https://github.com/GottahaveFaithK/pi-security-layer/blob/f8fc1cd16e89da01ee90c0c3fe23892b4852c34b/src/jev/client.ts) at the pinned commit. |

## When to use

- Pi users who want fewer approval prompts for routine actions while risky ones still stop for review.
- Mismatch: a hardened sandbox; the author calls it a prototype.

## How it works

`src/jev/client.ts` and `src/jev/transport.ts` call Jev through `@typesafe-ai/sdk` with the proposed tool call and a bounded objective built from the user's own messages; `src/security/policy.ts` turns the normalised answers into allow, ask or block. Integration evidence: [`src/jev/client.ts`](https://github.com/GottahaveFaithK/pi-security-layer/blob/f8fc1cd16e89da01ee90c0c3fe23892b4852c34b/src/jev/client.ts).

## Get started

Build and run the offline tests; `scripts/try-jev.mjs` makes one live call with synthetic input.

```sh
git clone https://github.com/GottahaveFaithK/pi-security-layer && cd pi-security-layer
npm install
npm test                       # build + offline tests
TYPESAFE_API_KEY=... npm start  # launch Pi with the layer
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project report (PDF): [github.com/GottahaveFaithK/pi-security-layer/blob/f8fc1cd16e89da01ee90c0c3fe23892b4852c34b/Project%20Report.pdf](https://github.com/GottahaveFaithK/pi-security-layer/blob/f8fc1cd16e89da01ee90c0c3fe23892b4852c34b/Project%20Report.pdf)

## Limits and data handling

Tool-call details and recent user messages go to TypeSafe. Class project and prototype. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit f8fc1cd16e89](https://github.com/GottahaveFaithK/pi-security-layer/tree/f8fc1cd16e89da01ee90c0c3fe23892b4852c34b). Inspected the README, licence status (no licence file) and `src/jev/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
