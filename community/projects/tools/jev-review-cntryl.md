# jev-review by cntryl (local CLI that runs typed Jev reviews of diffs, bug hunts, optimizations, issues, docs and GitHub backlogs; findings are leads to verify)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

TypeScript CLI that turns saved evidence (a Git diff, a named contract, issue or backlog JSON) into typed Jev questions for eight review modes: code, bughunt, optimize, adversarial-review, issue, document, prioritize and backlog. Jev returns probabilities and categories, and the README treats every positive as a lead that needs a source check or a deterministic test, not proof. A dry run writes the requests without calling TypeSafe, and backlog mutation plans need explicit approval. The README calls the repository a local evaluation build that is not published to npm.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cntryl/jev-review) |
| Maintainer | [cntryl](https://github.com/cntryl). Independently curated. |
| Format | TypeScript CLI (Node.js 22.18+, linked locally with `npm link`) |
| Requirements | Node.js 22.18+; a TypeSafe API key in `TYPESAFE_API_KEY` or `~/.config/typesafe/jev.key`. |
| License | [MIT](https://github.com/cntryl/jev-review/blob/d07d5cf9e38e33a054de42b9bed5f7f7548a03de/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/cntryl/jev-review/blob/d07d5cf9e38e33a054de42b9bed5f7f7548a03de/src/jev.ts) at the pinned commit. |

## When to use

- Teams who want cheap, typed second opinions on a diff or backlog, with each lead checked by a test or the source.
- Mismatch: patch-ready review comments; Jev returns probabilities and categories, not explanations.

## How it works

`src/jev.ts` posts the built review request to `https://api.typesafe.ai/v1/systemone` (default model `jev-latest`) with a request deadline; the CLI keeps the key out of requests and receipts. Integration evidence: [`src/jev.ts`](https://github.com/cntryl/jev-review/blob/d07d5cf9e38e33a054de42b9bed5f7f7548a03de/src/jev.ts).

## Get started

Build and link the CLI, then review a diff against a contract.

```sh
git clone https://github.com/cntryl/jev-review && cd jev-review
npm install && npm run ci && npm link
jev-review code /path/to/repo --base origin/main --head HEAD --contract docs/product-contract.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/cntryl/jev-review/tree/main/bench](https://github.com/cntryl/jev-review/tree/main/bench)

## Limits and data handling

TypeSafe receives the evidence you supply: diff chunks, contract and file contents, and changed file names inferred from Git. Early local-evaluation build; not on npm.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit d07d5cf9e38e](https://github.com/cntryl/jev-review/tree/d07d5cf9e38e33a054de42b9bed5f7f7548a03de). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
