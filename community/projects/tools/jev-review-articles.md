# jev-review by Hazrien Nazman (scores a draft article the way an editor would, in one Jev call)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Single-file Python CLI (with a matching Rust build) that scores a Markdown draft on headline, opening, clarity and whether a reader reaches the end, runs yes/no checks such as "reads as AI-written" and "long stretch with no heading, image or code", and prints a per-section table. It can compare alternative headlines or two versions of a draft, average several runs, log results, and exit non-zero when your targets are missed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Yeinz0296/jev-review) |
| Maintainer | [Hazrien Nazman (Yeinz0296)](https://github.com/Yeinz0296). Independently curated. |
| Format | Python CLI (single file, no dependencies) + Rust CLI |
| Requirements | Python 3.9+ (or Rust/cargo); a TypeSafe API key in `JEV_API_KEY`. |
| License | [MIT](https://github.com/Yeinz0296/jev-review/blob/bac35a6e0d8a2ab64a6097c556253b8db4f14011/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_review.py`](https://github.com/Yeinz0296/jev-review/blob/bac35a6e0d8a2ab64a6097c556253b8db4f14011/jev_review.py) at the pinned commit. |

## When to use

- Writers and editors who want a quick, repeatable score of a draft before publishing, or to compare headlines.
- Mismatch: fact-checking or line editing; it scores, it does not rewrite.

## How it works

`jev_review.py` sends the draft as state with the score and check questions from `questions.json` to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`) in one request per run; the Rust version in `rust/` sends the same questions. Integration evidence: [`jev_review.py`](https://github.com/Yeinz0296/jev-review/blob/bac35a6e0d8a2ab64a6097c556253b8db4f14011/jev_review.py).

## Get started

Install with pipx or uvx from GitHub, set your key and point it at a draft.

```sh
pipx install git+https://github.com/Yeinz0296/jev-review
export JEV_API_KEY=...
jev-review article.md --runs 3
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/Yeinz0296/jev-review/blob/main/examples/config.json](https://github.com/Yeinz0296/jev-review/blob/main/examples/config.json)

## Limits and data handling

The draft is sent to TypeSafe. Scores are Jev's judgments against the author's rubric, not reader data.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit bac35a6e0d8a](https://github.com/Yeinz0296/jev-review/tree/bac35a6e0d8a2ab64a6097c556253b8db4f14011). Inspected the README, LICENSE and `jev_review.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
