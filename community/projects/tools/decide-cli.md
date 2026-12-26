# decide-cli

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Command-line tool for System One decision APIs, with yes/no (noul), choice, score and box primitives, multi-question specs, a three-state gate and profile comparison; supports Jev and the Gemini Decisions API.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kongenpei/decide-cli) |
| Maintainer | [kongenpei](https://github.com/kongenpei). Independently curated. |
| Format | Node.js/Bun CLI (MIT) |
| Requirements | Node.js 20+ or Bun; a JEV_API_KEY for Jev or a GEMINI_API_KEY for Gemini. |
| License | [MIT](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/providers/jev.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/providers/jev.ts), [src/config.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/config.ts) at the pinned commit. |

## When to use

- You want typed decisions from the shell or CI with exit codes.
- You want to compare Jev and Gemini decision profiles on the same dataset.

## How it works

Profiles choose a provider; the Jev provider posts to `https://api.typesafe.ai/v1/systemone` with model jev-latest. Commands print typed answers, and decide gate maps probabilities to exit codes 0 (pass), 1 (fail) or 3 (uncertain). Integration evidence: [src/providers/jev.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/providers/jev.ts), [src/config.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/config.ts) at the pinned commit.

## Get started

```sh
npx decide-cli --help
echo 'Duplicate charge on my order, refund today.' | decide yesno 'Requests a refund?'
```

Live calls need a key. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/README.md)
- Jev integration: [src/providers/jev.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/providers/jev.ts)
- Jev integration: [src/config.ts](https://github.com/kongenpei/decide-cli/blob/c8473b746d3c9b621168440e8d2a613c6531320b/src/config.ts)

## Limits and data handling

Supports custom base URLs and gateways, so check which endpoint a profile uses. Live calls may incur provider charges.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit c8473b746d3c](https://github.com/kongenpei/decide-cli/tree/c8473b746d3c9b621168440e8d2a613c6531320b). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
