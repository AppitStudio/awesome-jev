# code-search-jev by voxmenthe (semantic code search CLI that uses Jev to rank files and line ranges)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A command-line code search for agents and people: ask about a behaviour in plain English and get ranked files with exact line ranges. Lexical retrieval over code, prose, symbols and paths builds a shortlist; one Jev request routes it to files and symbols, and a second judges each region against a rubric. Nothing is generated, so every result is a real location. `--mode lexical` runs fully offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/voxmenthe/code-search-jev) |
| Maintainer | [voxmenthe](https://github.com/voxmenthe) (Jeff Coggshall). Independently curated. |
| Format | Node CLI (`csj`; npm `code-search-jev`) |
| Requirements | Node 22.18+, Git, and `TYPESAFE_API_KEY` for smart search. |
| License | [Apache-2.0](https://github.com/voxmenthe/code-search-jev/blob/679a6af1826c49fc7e15e5054a2bc1b5e5354011/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/voxmenthe/code-search-jev/blob/679a6af1826c49fc7e15e5054a2bc1b5e5354011/src/jev.ts) at the pinned commit. |

## When to use

- You or your agent search unfamiliar code with words that don't appear in it.
- Mismatch: if source excerpts must not leave your machine (use `--mode lexical`).

## How it works

`src/jev.ts` packs directory inventories, 16-option file menus and symbol menus into Choice and Score questions under a 48,000-byte envelope and sends them to TypeSafe; the README reports about 2.5 requests and 17,900 input tokens per query on its development set, and repeat questions on an unchanged tree are served from a local cache. Integration evidence: [`src/jev.ts`](https://github.com/voxmenthe/code-search-jev/blob/679a6af1826c49fc7e15e5054a2bc1b5e5354011/src/jev.ts).

## Get started

Install from npm and search a repository.

```sh
npm install -g code-search-jev
export TYPESAFE_API_KEY=...
csj "charging judge usage even when response parsing fails" -d /path/to/repo
csj "retry logic" --mode lexical   # offline, no Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- npm package: [www.npmjs.com/package/code-search-jev](https://www.npmjs.com/package/code-search-jev)
- Evaluation harness: [github.com/voxmenthe/code-search-jev/tree/679a6af1826c49fc7e15e5054a2bc1b5e5354011/eval](https://github.com/voxmenthe/code-search-jev/tree/679a6af1826c49fc7e15e5054a2bc1b5e5354011/eval)

## Limits and data handling

Smart search sends selected source excerpts and file inventories to TypeSafe; `.env*` and credential files are excluded. The npm registry showed 1.0.0 at review time while the repository's package.json is 1.2.0, so install from source for the latest version. Cost and quality numbers are the author's; not re-run here.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 679a6af1826c](https://github.com/voxmenthe/code-search-jev/tree/679a6af1826c49fc7e15e5054a2bc1b5e5354011). Inspected the README, LICENSE, package.json and `src/jev.ts` at the pinned commit and checked the npm registry; the CLI was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
