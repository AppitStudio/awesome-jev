# jephos by Oliver Allweyer (reshapes large filter, label, rank, group, match and search jobs into fewer Jev requests and checks the reshape keeps the score)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python library and CLI for running decision models over datasets too large to judge item by item. It packs many judgments into one request, shows each item a shortlist of options, blocks pairs before matching, or walks a tree with one Choice per level, across seven primitives (filter, label, rank, group, search, minimize, match). A fit step measures a slice against the brute-force result and picks the cheapest settings above a tolerance (default 97%); the README's SciFact example goes from 1,200 requests to 48 with the same AUROC. Early work in progress.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/oallw/jephos) |
| Maintainer | [Oliver Allweyer (oallw)](https://github.com/oallw). Independently curated. |
| Format | Python library + CLI |
| Requirements | Python 3.11+, `uv` or pip, and a TypeSafe key with the `typesafe` extra (`typesafe-sdk>=0.7.0`). |
| License | [MIT](https://github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jephos/backend/typesafe.py`](https://github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/jephos/backend/typesafe.py) at the pinned commit. |

## When to use

- Batch jobs with thousands of Jev judgments (screening, labelling, dedup, matching) where request count and tokens matter.
- Mismatch: a handful of decisions, or tasks where packing changes the answer; run the fit step first.

## How it works

`jephos/backend/typesafe.py` sends the packed questions through the official `typesafe-sdk` to `/v1/systemone`, with concurrency-aware scheduling and split-on-failure; the benchmark harness in `bench/` compares each reshape against brute force. Integration evidence: [`jephos/backend/typesafe.py`](https://github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/jephos/backend/typesafe.py).

## Get started

Install from the repository (not on PyPI yet) and try the filter primitive.

```sh
uv tool install "jephos[typesafe,cli] @ git+https://github.com/oallw/jephos"
export TYPESAFE_API_KEY=...
jephos filter "Does this abstract support the claim?" pairs.txt --warmup 30
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/bench/RESULTS.md](https://github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/bench/RESULTS.md)
- Usage: [github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/docs/USAGE.md](https://github.com/oallw/jephos/blob/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab/docs/USAGE.md)

## Limits and data handling

Item text goes to TypeSafe. The maintainer's measurements are small (one to five samples of 60 to 1,200 items per row), and `search` and `minimize` rest on simulations. Early work in progress.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit d0b27c7bfa94](https://github.com/oallw/jephos/tree/d0b27c7bfa94f3fdc665c730cd35cac1d33a45ab). Inspected the README, LICENSE and `jephos/backend/typesafe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
