# qvec

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Research code and recorded data for representing documents as vectors of Jev answers to readable questions, with per-question similarity explanations.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tsjshg/qvec) |
| Maintainer | [tsjshg](https://github.com/tsjshg). Independently curated. |
| Format | Python library and research scripts |
| Requirements | Python with NumPy, SciPy, scikit-learn and httpx (upstream used Python 3.14); a TypeSafe API key only for new model answers. |
| License | [MIT](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [qvec.py](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/qvec.py) at the pinned commit. |

## When to use

- You want document similarity that can be explained through named questions.
- You are studying how decision-model answers complement lexical or dense retrieval.

## How it works

Each document and query is passed to jev-1.13.0 with a fixed set of yes/no, choice and ordered questions. The resulting probabilities become named vector dimensions, which are standardized and compared with cosine similarity. The library splits each similarity into contributions from individual questions, and the experiments combine qvec with lexical and dense retrieval. Integration evidence: [qvec.py](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/qvec.py) at the pinned commit.

## Get started

Reproduce the paper's tables from the released answers without an API key:

```sh
git clone https://github.com/tsjshg/qvec.git
cd qvec
pip install -r requirements.txt
python3 locov1.py table --task summscreen
python3 locov1.py explain --task summscreen --query 124 --against bm25
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/README.md)
- docs/walkthrough.md: [docs/walkthrough.md](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/docs/walkthrough.md)
- LICENSE-DATA.md: [LICENSE-DATA.md](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/LICENSE-DATA.md)
- Jev integration: [qvec.py](https://github.com/tsjshg/qvec/blob/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae/qvec.py)

## Limits and data handling

Published retrieval results are upstream-reported and cover two long-document tasks. Re-asking the full datasets sends documents to TypeSafe and, according to the README, takes about 31 million input tokens for SummScreen and 290 million for GovReport. Code is MIT; questions, prompts and recorded answers are CC BY 4.0. Source datasets have separate terms and are not included.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 0b85fc18be9d](https://github.com/tsjshg/qvec/tree/0b85fc18be9d1c98e3b68c848908e2aa4ea637ae). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
