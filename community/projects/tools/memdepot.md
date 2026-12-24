# memdepot

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Local shared memory for AI coding tools (Claude Code, Codex) that searches one database on your computer, with an optional, off-by-default reranker that uses TypeSafe Jev to put the right memory first.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/welldoingk/memdepot) |
| Maintainer | [welldoingk](https://github.com/welldoingk). Independently curated. |
| Format | Python CLI and tool integration (uv tool; MIT) |
| Requirements | uv and git, Claude Code or Codex; optional TypeSafe API key for Jev reranking. |
| License | [MIT](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/memdepot/checker.py`](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/src/memdepot/checker.py) at the pinned commit. |

## When to use

- You want decisions and notes from one coding agent to be findable by another, stored locally.
- You want an optional Jev reranking step over local search results.

## How it works

memdepot keeps memories in one local file and searches by words, dates and, with an optional local model, meaning. If you add your own key and turn it on, an outside model reads the search results and reorders them; the README names TypeSafe `jev-1.16.0` for this step. Integration evidence: [`src/memdepot/checker.py`](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/src/memdepot/checker.py).

## Get started

```sh
uv tool install git+https://github.com/welldoingk/memdepot
memdepot setup
```

The paid-model reranking is off until you turn it on; when enabled it sends pieces of memories to TypeSafe and costs money. Not installed on the review host.

## Examples and demos

- Jev checker: [github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/src/memdepot/checker.py](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/src/memdepot/checker.py)
- Korean README: [github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/README.ko.md](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/README.ko.md)
- Project README: [github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/README.md](https://github.com/welldoingk/memdepot/blob/3c48f80e371b0e9957ce986d0cb32fa797a33ed7/README.md)

## Limits and data handling

Beta. Reranking sends memory fragments to TypeSafe and is billed to your account; the README estimates cost per 1,000 searches. Default search is local and needs no key.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 3c48f80e371b](https://github.com/welldoingk/memdepot/tree/3c48f80e371b0e9957ce986d0cb32fa797a33ed7). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
