# playwright-decide by Alexander Roy (a toDecide() matcher for Playwright: natural-language assertions answered by Jev or another decision API)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Adds `expect(...).toDecide('The text is in Spanish')` to Playwright Test. The subject can be a locator's text or HTML, a page, a screenshot, an API response or any value; it is sent with your instruction to a decision model and the test passes when the returned probability clears a threshold (0.7 by default). Jev is the default provider; OpenAI Decisions or a custom backend can be swapped in. Supports negation, soft assertions, a non-failing `decide()` that returns the probability, and screenshot input. Decisions are not retried because they cost money and are not deterministic. Published on npm as 0.1.0.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/blunderdome/playwright-decide) |
| Maintainer | [Alexander Roy (blunderdome)](https://github.com/blunderdome). Independently curated. |
| Format | TypeScript npm package (`playwright-decide` 0.1.0) |
| Requirements | Node 22+, `@playwright/test` 1.62+, and `TYPESAFE_API_KEY` for Jev (or `OPENAI_API_KEY` for OpenAI). Each assertion is a billed API call. |
| License | [MIT](https://github.com/blunderdome/playwright-decide/blob/c66d8e0230d39bee7bb75cfbac787de5cde4a715/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/jev.ts`](https://github.com/blunderdome/playwright-decide/blob/c66d8e0230d39bee7bb75cfbac787de5cde4a715/src/providers/jev.ts) at the pinned commit. |

## When to use

- UI or content checks that are hard to express with selectors (language, tone, whether a chart trends up).
- Mismatch: exact-value assertions, or suites that must be deterministic and offline.

## How it works

`src/providers/jev.ts` posts a single Noul question with the subject as `state` to `https://api.typesafe.ai/v1/systemone` (model `jev-latest` by default; any System One host, including OpenRouter with `typesafe/jev-1.14`, can be configured). Screenshots are fitted into Jev's image size limits and sent as TypeSafe assets or OpenAI-style `image_url` parts. Integration evidence: [`src/providers/jev.ts`](https://github.com/blunderdome/playwright-decide/blob/c66d8e0230d39bee7bb75cfbac787de5cde4a715/src/providers/jev.ts).

## Get started

Install from npm, import `expect` from the package instead of `@playwright/test`, and set your key.

```sh
npm install --save-dev playwright-decide
export TYPESAFE_API_KEY=...
# in a spec: import { expect } from 'playwright-decide';
# await expect(page.locator('h1')).toDecide('The heading is phrased as a question');
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (usage, options, what gets sent): [github.com/blunderdome/playwright-decide/blob/c66d8e0230d39bee7bb75cfbac787de5cde4a715/README.md](https://github.com/blunderdome/playwright-decide/blob/c66d8e0230d39bee7bb75cfbac787de5cde4a715/README.md)
- Tests: [github.com/blunderdome/playwright-decide/tree/c66d8e0230d39bee7bb75cfbac787de5cde4a715/test](https://github.com/blunderdome/playwright-decide/tree/c66d8e0230d39bee7bb75cfbac787de5cde4a715/test)
- npm: [www.npmjs.com/package/playwright-decide](https://www.npmjs.com/package/playwright-decide)

## Limits and data handling

Locator text, HTML, screenshots or API bodies are sent to the configured provider. Results are probabilistic; a threshold does not make them deterministic. Companion to the same author's cypress-decide. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit c66d8e0230d3](https://github.com/blunderdome/playwright-decide/tree/c66d8e0230d39bee7bb75cfbac787de5cde4a715). Inspected the README, LICENSE and `src/providers/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
