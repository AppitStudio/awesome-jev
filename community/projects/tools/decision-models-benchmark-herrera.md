# Beyond General-Purpose LLMs by Christopher Herrera Magaña (paper and open benchmark: when are Jev and other decision models reliable enough to replace an LLM or rules in enterprise decisions)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A paper (Zenodo DOI 10.5281/zenodo.25074652) and benchmark that ask, task by task, which mechanism is the cheapest one that is reliable enough: rules, hosted decision models (Jev 1.14 and Microsoft-Decision-1.1), open decision models used zero-shot, or a general LLM. On synthetic refund/expense and tenant requests, Jev and Microsoft-Decision-1.1 got all 239 classification cases right in all three runs at about 30x and 80x lower cost per reliable answer than the LLM. No model reached the 97% bar on policy decisions; a rules-and-Jev agreement hybrid reached 94.7–96.1% with 15–17% escalated. Only the LLM was reliable on payable amounts. An offline check reproduces the rules results with no keys.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/christopherhm0029/decision-models-benchmark) |
| Maintainer | [Christopher Herrera Magaña (christopherhm0029)](https://github.com/christopherhm0029). Independently curated. |
| Format | Paper (PDF/HTML) + Python benchmark |
| Requirements | Python 3.11+ (standard library) for the offline check. Re-running hosted models needs your own keys; the author estimates about US$1.50. |
| License | [Apache-2.0 (code); CC BY 4.0 (paper, charts, data)](https://github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`benchmark/bench/run.py`](https://github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/benchmark/bench/run.py) at the pinned commit. |

## When to use

- Deciding whether a decision model can take over a classification, routing or policy step from an LLM or rules, and what to escalate.
- Mismatch: real customer data; every case here is synthetic and the samples are small.

## How it works

`benchmark/bench/run.py` sends each case to Jev through a gateway using the native System One request shape (key and base URL from the environment), alongside Microsoft-Decision-1.1, Foundry, an LLM and Laya runners; results are scored for reliability across three repetitions. Integration evidence: [`benchmark/bench/run.py`](https://github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/benchmark/bench/run.py).

## Get started

Read the paper, then run the offline check; add keys only if you want to re-run the hosted models.

```sh
git clone https://github.com/christopherhm0029/decision-models-benchmark.git
cd decision-models-benchmark/benchmark
./check_offline.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paper (HTML): [github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/paper/index.html](https://github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/paper/index.html)
- Benchmark README: [github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/benchmark/README.md](https://github.com/christopherhm0029/decision-models-benchmark/blob/df69cf38c92f64c945a46ef13ad75d70c305e55a/benchmark/README.md)
- Charts: [github.com/christopherhm0029/decision-models-benchmark/tree/df69cf38c92f64c945a46ef13ad75d70c305e55a/charts](https://github.com/christopherhm0029/decision-models-benchmark/tree/df69cf38c92f64c945a46ef13ad75d70c305e55a/charts)

## Limits and data handling

Synthetic data and small samples; not peer reviewed. The author discloses employment at Microsoft (one of the compared vendors) and states this is independent research on personal time. Hosted re-runs send synthetic cases to the providers.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit df69cf38c92f](https://github.com/christopherhm0029/decision-models-benchmark/tree/df69cf38c92f64c945a46ef13ad75d70c305e55a). Inspected the README, LICENSE and LICENSE-CONTENT, the benchmark README and `benchmark/bench/run.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
