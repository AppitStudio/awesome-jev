# actual-jev by Alessandro Cifani (CLI that categorises uncategorised Actual Budget transactions with Jev)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

Command-line tool for Actual Budget users: it finds uncategorised transactions and split items, asks Jev to pick a category from your own category list (using a few already-categorised examples per category), and lets you review each suggestion, preview with `--dry-run`, or apply only suggestions at or above a confidence threshold with `--auto`. Transfers are skipped and conflicting payee history is left for manual review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/acifani/actual-jev) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/acifani/actual-jev#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT CLI on npm; you supply an Actual Budget server and a TypeSafe API key. Checked 2026-11-29. |
| Jev evidence | [`src/classifier.ts`](https://github.com/acifani/actual-jev/blob/62fc061fe76f769bd81d81256bdf886b9fad97a1/src/classifier.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Alessandro Cifani](https://github.com/acifani). Independently curated. |
| Format | TypeScript CLI (npm) |
| Platform and availability | Node.js 24 CLI (npm `actual-jev`). |
| Jev's role | Jev picks a category from your list with a confidence; you or the threshold decide what is applied. |
| Requirements | Node.js 24.10+, an Actual Budget server and a TypeSafe API key. |
| License | [MIT](https://github.com/acifani/actual-jev/blob/62fc061fe76f769bd81d81256bdf886b9fad97a1/LICENSE) |

## When to use

- Actual Budget users with a backlog of uncategorised transactions.
- Mismatch: banks or budgeting apps other than Actual.

## How it works

`src/classifier.ts` sends each transaction with category names, notes and up to three examples per category to TypeSafe's System One API through `@typesafe-ai/sdk` (`jev-latest`) as one Choice question. Integration evidence: [`src/classifier.ts`](https://github.com/acifani/actual-jev/blob/62fc061fe76f769bd81d81256bdf886b9fad97a1/src/classifier.ts).

## Get started

Install from npm, run setup once, then preview before applying.

```sh
npm install -g actual-jev
actual-jev setup
actual-jev --dry-run
actual-jev --auto   # applies suggestions with confidence >= 0.9
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/actual-jev](https://www.npmjs.com/package/actual-jev)

## Limits and data handling

Transaction details, category names and notes, and a few categorised examples are sent to TypeSafe.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 62fc061fe76f](https://github.com/acifani/actual-jev/tree/62fc061fe76f769bd81d81256bdf886b9fad97a1). Inspected the README, LICENSE and `src/classifier.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
