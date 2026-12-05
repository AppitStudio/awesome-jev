# Jev-BAH by Samson Liu (research code: when is a paid Jev call worth it for choosing an agent skill over free hybrid retrieval?)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Research software from the University of Alberta on budget-aware skill selection. Hybrid retrieval (BM25 plus a MiniLM dense encoder, fused with Reciprocal Rank Fusion) proposes 20 skills from the SkillRet corpus; an Agreement Gate answers with retrieval when both rankings agree and otherwise sends the task and candidates to Jev 1.14 in one paid request, and value-of-computation policies are compared at matched budgets. On the FRESH_1000 round the README reports Hit@1 of 0.609 for retrieval alone, 0.771 for always calling Jev and 0.769 for the gate, which called Jev on 653 of 1,000 tasks. Per-task records ship so the analyses can be reproduced offline without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/samsonliu11/Jev-BAH) |
| Maintainer | [Samson Liu](https://github.com/samsonliu11) (University of Alberta). Independently curated. |
| Format | Python research app (GUI + CLI) with frozen records, ledger and reproduction scripts |
| Requirements | Python 3 with the bundled installers; offline reproduction and synthetic runs need no key; live runs need your own TypeSafe API key and the SkillRet data extra. |
| License | [Apache-2.0](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`research_core/src/jev_bah/provider/typesafe_direct.py`](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/research_core/src/jev_bah/provider/typesafe_direct.py) at the pinned commit. |

## When to use

- Researchers and agent builders weighing the cost and accuracy of a decision-model call against free retrieval for tool or skill routing.
- Mismatch: a drop-in skill router for production agents; this is research code with a frozen pipeline.

## How it works

`research_core/src/jev_bah/provider/typesafe_direct.py` calls `https://api.typesafe.ai` with the pinned model `jev-1.14.0`, sending the task and its 20 fused candidates as one choice question; every request is reserved at its worst-case price and settled in a local SQLite ledger. Integration evidence: [`research_core/src/jev_bah/provider/typesafe_direct.py`](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/research_core/src/jev_bah/provider/typesafe_direct.py).

## Get started

Clone, install the core environment and run the offline reproduction or a synthetic Fake Provider run.

```sh
git clone https://github.com/samsonliu11/Jev-BAH.git
cd Jev-BAH
./install.sh                     # core: offline reproduction and synthetic runs
./install.sh --realdata --live   # adds SkillRet retrieval and live runs
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- User guide: [github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/USER_GUIDE.txt](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/USER_GUIDE.txt)
- Known limitations: [github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/KNOWN_LIMITATIONS.txt](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/KNOWN_LIMITATIONS.txt)
- Reproducibility notes: [github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/REPRODUCIBILITY.txt](https://github.com/samsonliu11/Jev-BAH/blob/8764fea84120676fcb6432d0ad8a3c2835edb989/REPRODUCIBILITY.txt)

## Limits and data handling

Live runs send tasks and candidate skills to TypeSafe and are billed to your key (the README lists the per-token price at the time). The Jev selections themselves are not redistributed, so offline reproduction recomputes statistics from stored records but cannot re-check Jev's answers. Results are the author's own runs.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 8764fea84120](https://github.com/samsonliu11/Jev-BAH/tree/8764fea84120676fcb6432d0ad8a3c2835edb989). Inspected the README, LICENSE and `research_core/src/jev_bah/provider/typesafe_direct.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
