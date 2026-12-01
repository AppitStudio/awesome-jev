# semantic-lint by Schalk Neethling (experimental linter for HTML and JS/TS that asks Jev about meaning, such as vague link text or doc comments that no longer match the code)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Spike that reports problems which depend on what words mean, which pattern-matching linters cannot see: a "click here" link, an aria-label that does not tell controls apart, a postal-code field typed as a number, a test title that does not match its body. Parsers (parse5, tree-sitter, optional Playwright and axe) pick small candidates and code decides what it can; only what is left becomes Noul and Choice questions to Jev, cached on disk. Nine HTML and ten JS/TS rules; the README says seven of the JS/TS rules are opt-in because an independent labelling panel did not back most of their findings. Also ships a Claude Code plugin. Formerly named jev-lint.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/schalkneethling/semantic-lint) |
| Maintainer | [Schalk Neethling](https://github.com/schalkneethling). Independently curated. |
| Format | TypeScript CLI and Claude Code plugin (run from a checkout; not on npm yet) |
| Requirements | Node.js 24+ and pnpm; a TypeSafe API key; Playwright with Chromium only for linting URLs. |
| License | [MIT](https://github.com/schalkneethling/semantic-lint/blob/3df1a7395eefced56c2c1675e51f16eb51c51532/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/engine/client.ts`](https://github.com/schalkneethling/semantic-lint/blob/3df1a7395eefced56c2c1675e51f16eb51c51532/src/engine/client.ts) at the pinned commit. |

## When to use

- Front-end and accessibility-minded teams curious what a decision model catches that regex linters miss.
- Mismatch: a stable CI gate; it is a spike, and several rules are opt-in for accuracy reasons.

## How it works

`src/engine/client.ts` sends each rule's Noul and Choice questions to Jev with `@typesafe-ai/sdk`; rules in `src/rules/` combine the probabilities with code facts into error, warn or review findings. Integration evidence: [`src/engine/client.ts`](https://github.com/schalkneethling/semantic-lint/blob/3df1a7395eefced56c2c1675e51f16eb51c51532/src/engine/client.ts).

## Get started

Run from a checkout until the first npm release.

```sh
git clone https://github.com/schalkneethling/semantic-lint && cd semantic-lint
pnpm install
export TYPESAFE_API_KEY=...
pnpm lint path/to/project
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Findings write-up: [github.com/schalkneethling/semantic-lint/blob/main/docs/findings.md](https://github.com/schalkneethling/semantic-lint/blob/main/docs/findings.md)

## Limits and data handling

Snippets of your code and markup are sent to TypeSafe. The README's own findings note where rules failed. Not yet published to npm.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 3df1a7395eef](https://github.com/schalkneethling/semantic-lint/tree/3df1a7395eefced56c2c1675e51f16eb51c51532). Inspected the README, LICENSE and `src/engine/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
