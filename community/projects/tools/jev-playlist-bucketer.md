# jev-playlist-bucketer by gdsmith1 (sorts a playlist CSV into genre buckets with one Jev call per album)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Sorts a playlist CSV into genre buckets. Each album is described to Jev once, using Last.fm crowd tags and similar artists, and scored against every bucket; songs inherit their album's buckets. It caches results, has dry-run, sampling and demo modes, and writes an HTML dashboard of your library.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gdsmith1/jev-playlist-bucketer) |
| Maintainer | [gdsmith1](https://github.com/gdsmith1). Independently curated. |
| Format | Python CLI (Poetry) |
| Requirements | Python with Poetry, a TypeSafe key (not needed with `--dry-run`) and a Last.fm API key. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`bucketer/jev.py`](https://github.com/gdsmith1/jev-playlist-bucketer/blob/a087e1ad3e81ba784220858737e6319008f23989/bucketer/jev.py) at the pinned commit. |

## When to use

- You have a large playlist export and want it split into genre buckets you define.
- Mismatch: if you want streaming-service integration; it works on a CSV.

## How it works

`bucketer/jev.py` uses the official `typesafe_sdk` (`jev-latest`) to ask one Score question per bucket per album and caches the answers on disk; albums that clear no bucket's threshold go to `other`. Integration evidence: [`bucketer/jev.py`](https://github.com/gdsmith1/jev-playlist-bucketer/blob/a087e1ad3e81ba784220858737e6319008f23989/bucketer/jev.py).

## Get started

Install with Poetry, add your keys to `.env`, and try a dry run or a sample first.

```sh
git clone https://github.com/gdsmith1/jev-playlist-bucketer
cd jev-playlist-bucketer
poetry install
poetry run python -m bucketer path/to/playlist.csv --dry-run
poetry run python -m bucketer path/to/playlist.csv --sample 20
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Options: [github.com/gdsmith1/jev-playlist-bucketer/blob/a087e1ad3e81ba784220858737e6319008f23989/README.md#usage](https://github.com/gdsmith1/jev-playlist-bucketer/blob/a087e1ad3e81ba784220858737e6319008f23989/README.md#usage)

## Limits and data handling

Album, artist and tag text go to TypeSafe and Last.fm. Without `--limit` or `--sample` every uncached album is a paid call. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit a087e1ad3e81](https://github.com/gdsmith1/jev-playlist-bucketer/tree/a087e1ad3e81ba784220858737e6319008f23989). Inspected the README, repository root (no LICENSE file) and `bucketer/jev.py` at the pinned commit; not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
