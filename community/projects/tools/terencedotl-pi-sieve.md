# Pi Sieve by Terence.L (a Pi coding-agent extension that hands on-demand judgments to Jev: outcome checks, evidence, memory lookup and picking the next action)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Pi extension that gives the main model a set of tools it can call when it needs a quick typed judgment. Jev classifies whether an operation succeeded, weighs evidence for a hypothesis, retrieves project memories and guides, scores candidate actions and returns the best one, and can browse and crawl pages by choosing among observed controls inside one bounded call. Sieve never executes a selected action itself, and `/sieve status` shows whether Jev was used. Different project from the separately listed pi-sieve suite by DrMkdaddy.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/terencedotl/pi-sieve) |
| Maintainer | [Terence.L](https://github.com/terencedotl). Independently curated. |
| Format | Pi agent extension (TypeScript) |
| Requirements | Pi 0.86.1 (`>=0.86.1 <0.87.0`), Node.js 22.19+ and a TypeSafe API key (saved through Pi's own auth store). |
| License | [Apache-2.0](https://github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/src/jev.ts) at the pinned commit. |

## When to use

- Pi users who want the main model to offload quick outcome, evidence and choice judgments to a cheap typed model.
- Mismatch: other coding agents, or Pi versions outside the pinned 0.86.x range.

## How it works

`src/jev.ts` posts typed `choice`, `score` and `noul` questions to `https://api.typesafe.ai/v1/systemone`; the tools in `src/index.ts` turn the answers into `selected` options, outcome labels or retrieved references, and report `available: false` when Jev can't be reached. Integration evidence: [`src/jev.ts`](https://github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/src/jev.ts).

## Get started

Install it from GitHub with the Pi CLI, add your TypeSafe key when Pi asks, then let the main model call the Sieve tools.

```sh
pi install git:github.com/terencedotl/pi-sieve
pi list
# in Pi: /sieve status   (shows whether Jev answered the last call)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decision profile example: [github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/examples/decisions/payment-diagnostic.json](https://github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/examples/decisions/payment-diagnostic.json)
- Privacy and credentials: [github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/PRIVACY.md](https://github.com/terencedotl/pi-sieve/blob/23475408c1c9571df0d0d54b8b69bc989f51c2c6/PRIVACY.md)

## Limits and data handling

Context, options and page content you pass to Sieve go to TypeSafe. The README marks action selection as experimental with no proven speed or accuracy gain. The published release is v1.0.0; the reviewed commit is an unreleased 1.3.1 candidate. See the repository's PRIVACY.md for credential handling.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 23475408c1c9](https://github.com/terencedotl/pi-sieve/tree/23475408c1c9571df0d0d54b8b69bc989f51c2c6). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
