# Naukri Job Fit by kundalik-dev (Chrome extension where Jev colours each Naukri job card by fit with your resume)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Chrome extension that paints a red, orange or green bar on each Naukri job card as you scroll, scored against your own profile and tech stack. Jev (`typesafe/jev-1.14` via OpenRouter's Decisions API) does the scoring; a chat model you choose parses your profile once and writes a gap analysis only when you click a job.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kundalik-dev/naukari-jev-chrome-extension) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/kundalik-dev/naukari-jev-chrome-extension#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build with no LICENSE file; Jev and chat-model calls are billed to your own OpenRouter key (the README estimates about $0.04 per 1,000 jobs scored). Checked 2026-12-17. |
| Jev evidence | [`src/background/jev.ts`](https://github.com/kundalik-dev/naukari-jev-chrome-extension/blob/3d9ccfb5e30d646d0c8b140ccc6e61f33c970345/src/background/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [kundalik-dev](https://github.com/kundalik-dev). Independently curated. |
| Format | Chrome extension (TypeScript, built with npm) |
| Platform and availability | Chrome (load the built `dist/` folder unpacked); works on naukri.com search pages. |
| Jev's role | Scorer: Jev answers a four-way fit question for each job card; a chat model only parses the profile and writes on-demand gap analyses, never the score. |
| Requirements | Node.js and npm to build, Chrome, and an OpenRouter API key (the README recommends a dedicated key with a spend limit). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You browse Naukri listings and want a quick visual fit signal against your own stack.
- Mismatch: if you want an open-source licence or use job sites other than Naukri.

## How it works

`src/background/jev.ts` sends each job card and your parsed profile to OpenRouter's Decisions endpoint with `typesafe/jev-1.14`; `src/background/chat.ts` handles profile parsing and the gap analysis. Integration evidence: [`src/background/jev.ts`](https://github.com/kundalik-dev/naukari-jev-chrome-extension/blob/3d9ccfb5e30d646d0c8b140ccc6e61f33c970345/src/background/jev.ts).

## Get started

Build the extension, load it unpacked, then add your OpenRouter key and profile in Settings.

```sh
git clone https://github.com/kundalik-dev/naukari-jev-chrome-extension
cd naukari-jev-chrome-extension
npm install
npm run build   # then chrome://extensions → Load unpacked → dist/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture plan: [github.com/kundalik-dev/naukari-jev-chrome-extension/blob/3d9ccfb5e30d646d0c8b140ccc6e61f33c970345/PLAN.md](https://github.com/kundalik-dev/naukari-jev-chrome-extension/blob/3d9ccfb5e30d646d0c8b140ccc6e61f33c970345/PLAN.md)

## Limits and data handling

Job-card text and your parsed profile go to OpenRouter (and on to TypeSafe for Jev). Scores are a coarse four-way signal. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 3d9ccfb5e30d](https://github.com/kundalik-dev/naukari-jev-chrome-extension/tree/3d9ccfb5e30d646d0c8b140ccc6e61f33c970345). Inspected the README, repository root (no LICENSE file), `src/background/jev.ts` and `src/background/chat.ts` at the pinned commit; the extension was not built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
