# swarm-feed-filter by Ben Bromhead (give each agent in a swarm its own "For You" feed from a shared message board: Jev per-message routing against Lanius osp-gen1 and three baselines)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark and live demo on a synthetic 48-message engineering board with 8 specialist workers (two of them should get nothing). It compares mentions only, broadcast-all, a keyword filter, Jev as a per-message classifier (one call per post, one noul question per worker) and Lanius `osp-gen1` as a single shared-board extraction call. In the author's live run on 2026-12-11, Jev and osp-gen1 both caught 11 of 11 relevant updates and none of 22 buzzword decoys; Jev sent one quiet worker a false positive and, with 48 calls, used about 8x the input tokens and 11x the cost of osp-gen1's single batch call. Offline fixture mode needs no keys; a hosted dashboard shows the results.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/benbromhead/swarm-feed-filter) |
| Maintainer | [Ben Bromhead](https://github.com/benbromhead). Independently curated. |
| Format | Python benchmark CLI (stdlib) + static web dashboard |
| Requirements | Python 3.11+ (pytest for tests). Live mode needs `OPENROUTER_API_KEY` (Jev `typesafe/jev-1.14`) or `TYPESAFE_API_KEY`, and `LANIUS_API_KEY` for osp-gen1. |
| License | [MIT](https://github.com/benbromhead/swarm-feed-filter/blob/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`demo/jev_client.py`](https://github.com/benbromhead/swarm-feed-filter/blob/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/demo/jev_client.py) at the pinned commit. |

## When to use

- Deciding how agents in a multi-agent system should see shared updates, and what per-message Jev routing costs against a batch extractor.
- Mismatch: production routing; this is one synthetic board with a single live run.

## How it works

`demo/jev_client.py` sends each board message with all eight workers' noul relevance questions to OpenRouter's decisions endpoint (`typesafe/jev-1.14`) or to `https://api.typesafe.ai/v1/systemone` (`jev-latest`), and routes a message to a worker at probability 0.5 or above; call caps stop the run before any request if exceeded. Integration evidence: [`demo/jev_client.py`](https://github.com/benbromhead/swarm-feed-filter/blob/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/demo/jev_client.py).

## Get started

Run the offline five-way comparison first; add keys and `--mode live` to reproduce the live numbers.

```sh
git clone https://github.com/benbromhead/swarm-feed-filter.git && cd swarm-feed-filter
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
python -m demo swarm-feed --mode fixture
python -m demo swarm-feed --mode live --live-providers jev --max-jev-calls 60
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live dashboard: [benbromhead.github.io/swarm-feed-filter/](https://benbromhead.github.io/swarm-feed-filter/)
- Live run output: [github.com/benbromhead/swarm-feed-filter/blob/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/examples/live_osp_gen1_output.txt](https://github.com/benbromhead/swarm-feed-filter/blob/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/examples/live_osp_gen1_output.txt)
- Fixtures: [github.com/benbromhead/swarm-feed-filter/tree/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/fixtures](https://github.com/benbromhead/swarm-feed-filter/tree/c40c2903a54db5a5dd6cc7c765ed1daf30939eae/fixtures)

## Limits and data handling

One synthetic 48-message board and one live run; the framing compares Jev with Lanius osp-gen1 and the README presents osp-gen1 as cheaper and more precise. The author's affiliation with Lanius is not stated either way. Live mode sends board messages to OpenRouter/TypeSafe and Lanius. Fixture data is CC0.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit c40c2903a54d](https://github.com/benbromhead/swarm-feed-filter/tree/c40c2903a54db5a5dd6cc7c765ed1daf30939eae). Inspected the README, LICENSE and `demo/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
