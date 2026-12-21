# Jev v. The Court (jaaj)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Research project that hides court verdicts, lets Jev (`jev-1.16.0`) read US Supreme Court and Supreme Court of India cases piece by piece, then compares its predictions with real outcomes and seals live predictions with hashes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/awesamarth/jaaj) |
| Maintainer | [awesamarth](https://github.com/awesamarth). Independently curated. |
| Format | Bun/TypeScript research project and site (no license file) |
| Requirements | Bun and a `TYPESAFE_API_KEY`. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/src/lib/jev.ts) at the pinned commit. |

## When to use

- You want an example of evaluating a Jev model on a hidden-outcome prediction task with leak checks.
- You want to see sealed, hash-committed predictions on undecided cases.

## How it works

A Bun pipeline fetches and normalizes case data, strips leaks, runs Jev chunk by chunk through `src/lib/jev.ts`, exports metrics and a site, and seals live predictions in a ledger with SHA-256 hashes. Integration evidence: [`src/lib/jev.ts`](https://github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/src/lib/jev.ts).

## Get started

Install with Bun and put your TypeSafe key in a git-ignored `.env`; the README lists the pipeline commands.

```sh
git clone https://github.com/awesamarth/jaaj.git
cd jaaj
bun install
bun run site
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/src/lib/jev.ts](https://github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/src/lib/jev.ts)
- Project README: [github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/README.md](https://github.com/awesamarth/jaaj/blob/83eaafaf3e6f32635f7945bfb14d63157d9621b7/README.md)

## Limits and data handling

No license file, so no open-source license is granted. Running the pipeline needs a TypeSafe key and bills per call. Results are the author's own and were not independently reproduced.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit 83eaafaf3e6f](https://github.com/awesamarth/jaaj/tree/83eaafaf3e6f32635f7945bfb14d63157d9621b7). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
