# URL Sifter

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Cross-browser extension that screens a list of URLs by extracting page text and asking Jev yes/no questions, with named boolean expressions deciding which pages match.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RobertKHawley/URL-sifter) |
| Maintainer | [RobertKHawley](https://github.com/RobertKHawley). Independently curated. |
| Format | TypeScript Manifest V3 extension (MIT) |
| Requirements | Node.js to build from source (or a GitHub Releases build); a TypeSafe API key for Jev checks. Not in browser stores. |
| License | [MIT](https://github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/api/jev.ts`](https://github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/src/api/jev.ts) at the pinned commit. |

## When to use

- You need to screen a CSV/JSON list of URLs with calibrated Jev probabilities and local rules.
- You want a browser-extension example that calls System One from a Manifest V3 extension.

## How it works

Local rules pre-screen rows without an API call; optional Jev Noul questions score the rows and the extracted page text, and your own named expressions decide matches. The run can pause for review. Integration evidence: [`src/api/jev.ts`](https://github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/src/api/jev.ts).

## Get started

```sh
git clone https://github.com/RobertKHawley/URL-sifter.git
cd URL-sifter
npm install
npm run build
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/src/api/jev.ts](https://github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/src/api/jev.ts)
- Project README: [github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/README.md](https://github.com/RobertKHawley/URL-sifter/blob/f0ceacd3acb5e30603c4927856007c53f8057d35/README.md)

## Limits and data handling

Extracted page text and your questions are sent to TypeSafe with your API key (stored in the browser extension); the extension visits every URL you give it. Test only on pages you may screen.

## Review and maintenance

Reviewed **2026-12-22** (Europe/Sofia) at [commit f0ceacd3acb5](https://github.com/RobertKHawley/URL-sifter/tree/f0ceacd3acb5e30603c4927856007c53f8057d35). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
