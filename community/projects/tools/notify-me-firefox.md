# Notify Me (Firefox page watcher)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Firefox extension that watches public webpages and records when a condition written in natural language becomes true, evaluated by local Ollama or the TypeSafe Jev API.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Kartik11082/NotifyMe) |
| Maintainer | [Kartik11082](https://github.com/Kartik11082). Independently curated. |
| Format | Firefox extension built with TypeScript (no LICENSE file) |
| Requirements | Node.js 20+, Firefox 142+; optional Ollama or a Jev API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/shared/providers.ts`](https://github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/providers.ts) at the pinned commit. |

## When to use

- You want to be told when a public page meets a condition you describe in words.
- You want to compare a local model and Jev as page-condition judges.

## How it works

The dashboard captures a baseline snapshot, drafts the question with Ollama, and saves a watch. Scheduled background checks parse the page and ask the chosen evaluator, Ollama or Jev (`src/shared/providers.ts` calls `https://api.typesafe.ai`), whether the condition holds, logging every check. Integration evidence: [`src/shared/providers.ts`](https://github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/providers.ts).

## Get started

Build with npm and load the extension in Firefox as described in the README. Jev checks send page content to TypeSafe. Not run on the review host.

## Examples and demos

- Providers: [github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/providers.ts](https://github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/providers.ts)
- Checks: [github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/checks.ts](https://github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/src/shared/checks.ts)
- Project README: [github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/README.md](https://github.com/Kartik11082/NotifyMe/blob/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1/README.md)

## Limits and data handling

Work in progress (step 3 of the build plan). No LICENSE file, so reuse terms are unverified. Jev is one of two evaluator options.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 1ed1ab6da720](https://github.com/Kartik11082/NotifyMe/tree/1ed1ab6da720555e67dbf7f4a6e2d624c9c2ebc08fba7d1d95e7b21f78ee29f1). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
