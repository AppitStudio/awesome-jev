# cypress-decide by Alexander Roy (a .decide() command for Cypress: natural-language assertions answered by Jev or another decision API)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Adds `cy.get(...).decide('The text is in Spanish')` to Cypress. The subject (element text, HTML, a screenshot or any string or object) and your instruction go to a decision model, and the command fails when the probability misses the threshold. A Node plugin makes the API calls, so keys never reach the browser and there is no CORS setup. Jev is the default provider; OpenAI Decisions or a custom backend can be configured. Supports negative expectations and chaining. Published on npm as 0.1.0.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/blunderdome/cypress-decide) |
| Maintainer | [Alexander Roy (blunderdome)](https://github.com/blunderdome). Independently curated. |
| Format | TypeScript npm package (`cypress-decide` 0.1.0) |
| Requirements | Cypress 12+, Node, and `TYPESAFE_API_KEY` for Jev (or `OPENAI_API_KEY` for OpenAI) in the environment Cypress runs in. Each assertion is a billed API call. |
| License | [MIT](https://github.com/blunderdome/cypress-decide/blob/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/jev.ts`](https://github.com/blunderdome/cypress-decide/blob/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/src/providers/jev.ts) at the pinned commit. |

## When to use

- Cypress suites that need checks on language, tone or visual meaning that selectors cannot express.
- Mismatch: exact-value assertions, or suites that must be deterministic and offline.

## How it works

`src/providers/jev.ts` posts a Noul question with the subject as `state` to `https://api.typesafe.ai/v1/systemone` (default model `jev-latest`; OpenRouter or another System One host can be configured). The Node-side plugin registered with `setupDecide()` makes the request. Integration evidence: [`src/providers/jev.ts`](https://github.com/blunderdome/cypress-decide/blob/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/src/providers/jev.ts).

## Get started

Install from npm, register the Node plugin in `cypress.config.ts`, import the command in your support file and set your key.

```sh
npm install --save-dev cypress-decide
# cypress.config.ts: setupDecide(on, config, { provider: 'jev' })
# cypress/support/e2e.ts: import 'cypress-decide';
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/blunderdome/cypress-decide/blob/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/README.md](https://github.com/blunderdome/cypress-decide/blob/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/README.md)
- Example project: [github.com/blunderdome/cypress-decide/tree/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/example](https://github.com/blunderdome/cypress-decide/tree/9e981e91a6c1450b2bfc16655053f96cd44d8fdf/example)
- npm: [www.npmjs.com/package/cypress-decide](https://www.npmjs.com/package/cypress-decide)

## Limits and data handling

Element text, HTML or screenshots are sent to the configured provider. Results are probabilistic. Same author and design as playwright-decide. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 9e981e91a6c1](https://github.com/blunderdome/cypress-decide/tree/9e981e91a6c1450b2bfc16655053f96cd44d8fdf). Inspected the README, LICENSE and `src/providers/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
