# jev-table by kbj-sw (Japanese contact-list deduplication where Jev decides which rows are the same person)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Sample code for a DevelopersIO article: it finds the rows of a Japanese contact-list CSV that are likely the same person. Code first narrows 500,000 possible pairs to candidates by matching email, phone and name 2-grams, then Jev scores each pair on a three-level rubric (different, review, same). The README reports a 1,000-row synthetic list with all 163 true pairs marked same, at about $0.04 and under ten seconds.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kbj-sw/devio-jev-table) |
| Maintainer | [kbj-sw](https://github.com/kbj-sw). Independently curated. |
| Format | Python scripts |
| Requirements | Python 3 with `typesafe-sdk`; `TYPESAFE_API_KEY`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`dedupe.py`](https://github.com/kbj-sw/devio-jev-table/blob/5d7eb37394009c42a351dbd7a5d0343af8068702/dedupe.py) at the pinned commit. |

## When to use

- Teams cleaning Japanese contact lists with spelling, kana and address variants who want a cheap per-pair judgment and a human review band.
- Mismatch: names written in wholly different scripts (山田 vs ヤマダ) unless you match on furigana.

## How it works

`dedupe.py` builds candidate pairs in code, then sends each pair to Jev with the TypeSafe SDK as a Score question; the level descriptions in `LEVELS` are the judging rubric. Integration evidence: [`dedupe.py`](https://github.com/kbj-sw/devio-jev-table/blob/5d7eb37394009c42a351dbd7a5d0343af8068702/dedupe.py).

## Get started

Generate the synthetic list, estimate the cost with a dry run, then run it.

```sh
pip install typesafe-sdk
export TYPESAFE_API_KEY=...
python3 make_sample.py
python3 dedupe.py meibo.csv --dry-run
python3 dedupe.py meibo.csv
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Article: [dev.classmethod.jp/articles/typesafe-jev-table/](https://dev.classmethod.jp/articles/typesafe-jev-table/)
- Saved Jev outputs: [github.com/kbj-sw/devio-jev-table/tree/5d7eb37394009c42a351dbd7a5d0343af8068702/examples](https://github.com/kbj-sw/devio-jev-table/tree/5d7eb37394009c42a351dbd7a5d0343af8068702/examples)

## Limits and data handling

Rows sent for judging go to TypeSafe; the README warns to check contracts and internal rules before using real personal data. Synthetic data only in the repo. README in Japanese. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 5d7eb3739400](https://github.com/kbj-sw/devio-jev-table/tree/5d7eb37394009c42a351dbd7a5d0343af8068702). Inspected the README, licence status (no licence file) and `dedupe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
