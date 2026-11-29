# Pivoi by Jim Luo (CLI that audits where visitors look while a web page loads; optional Jev mode arbitrates focus and distraction)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Cold-start visual-attention auditing for web pages: Pivoi records first-screen loading in Chromium, aligns visual changes and layout shifts with visible elements, predicts where attention goes and which changes hijack it, and saves a self-contained offline HTML report; `pivoi diff` compares two reports. It runs fully locally by default with built-in saliency; `--jev-mode=ON` uses TypeSafe Jev to arbitrate focus and hijack decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Ross249/pivoi) |
| Maintainer | [Jim Luo](https://github.com/Ross249). Independently curated. |
| Format | Node.js CLI (npm `@jimluo/pivoi`) |
| Requirements | Node.js 20.12+ and Chromium (installed by `pivoi check --setup`); a TypeSafe key only for Jev mode. |
| License | [MIT](https://github.com/Ross249/pivoi/blob/0a6a94167adbe7c6923e706b5945bc632e274582/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/_JimLuo/status/2126864490256011609)). |
| Jev evidence | [`packages/04-arbiter-jev/src/remote.ts`](https://github.com/Ross249/pivoi/blob/0a6a94167adbe7c6923e706b5945bc632e274582/packages/04-arbiter-jev/src/remote.ts) at the pinned commit. |

## When to use

- Front-end developers checking whether loading states distract visitors.
- Mismatch: full usability testing with real users.

## How it works

`packages/04-arbiter-jev/src/remote.ts` posts frame and element evidence to `https://api.typesafe.ai/v1/systemone` when `--jev-mode=ON` and `JEV_API_KEY` are set; recorded cassettes allow replay without calls. Integration evidence: [`packages/04-arbiter-jev/src/remote.ts`](https://github.com/Ross249/pivoi/blob/0a6a94167adbe7c6923e706b5945bc632e274582/packages/04-arbiter-jev/src/remote.ts).

## Get started

Check dependencies, then audit a site or local dev server; add Jev mode with your key.

```sh
npx @jimluo/pivoi check --setup
npx @jimluo/pivoi example.com
export JEV_API_KEY=...
npx @jimluo/pivoi example.com --jev-mode=ON
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/@jimluo/pivoi](https://www.npmjs.com/package/@jimluo/pivoi)

## Limits and data handling

Jev mode sends page evidence to TypeSafe; the default mode is fully local.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 0a6a94167adb](https://github.com/Ross249/pivoi/tree/0a6a94167adbe7c6923e706b5945bc632e274582). Inspected the README, LICENSE and `packages/04-arbiter-jev/src/remote.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
