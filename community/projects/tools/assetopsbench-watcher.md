# AssetOpsBench Watcher

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Columbia HPML research extension of IBM AssetOpsBench benchmarking sub-second industrial alarm triage watcher agents built on TypeSafe Jev, Laya, and open LLMs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bhuvighosh3/AssetOpsBench-watcher) |
| Maintainer | [bhuvighosh3](https://github.com/bhuvighosh3). Independently curated. |
| Format | Python industrial alarm-triage research benchmark and watcher agents (Apache-2.0) |
| Requirements | Python 3.10+ and `TYPESAFE_API_KEY` / `JEV_BASE_URL` for Jev watcher runs (also evaluates Laya and Qwen/open-LLM baselines). |
| License | [Apache-2.0](https://github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/agent/watcher_agent/cli.py`](https://github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/src/agent/watcher_agent/cli.py) at the pinned commit. |

## When to use

- You want an open academic benchmark comparing zero-shot TypeSafe Jev watcher agents against Laya and open-LLM baselines on industrial alarm triage.
- You want to inspect evaluation scripts, councils/cascades, and saved Jev benchmark artifacts (`results/jev_eval_results.json`).

## How it works

Extends IBM AssetOpsBench with a watcher-agent harness (`src/agent/watcher_agent/`) that queries TypeSafe Jev (`https://api.typesafe.ai`) alongside Laya and Qwen/open-LLM backends for sub-second alarm triage, saving structured evaluation outputs under `results/`. Integration evidence: [`src/agent/watcher_agent/cli.py`](https://github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/src/agent/watcher_agent/cli.py).

## Get started

Clone the repository, review the README setup, and run the watcher CLI or inspect the saved evaluation JSON files under `results/`.

```sh
git clone https://github.com/bhuvighosh3/AssetOpsBench-watcher.git
cd AssetOpsBench-watcher
python3 -m src.agent.watcher_agent.cli --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Watcher agent CLI and Jev endpoint config: [github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/src/agent/watcher_agent/cli.py](https://github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/src/agent/watcher_agent/cli.py)
- Saved Jev evaluation results: [github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/results/jev_eval_results.json](https://github.com/bhuvighosh3/AssetOpsBench-watcher/blob/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b/results/jev_eval_results.json)

## Limits and data handling

Course research repository (Columbia COMS 6998 Fall 2026) covering multiple backends (Jev, Laya, Qwen). Reported benchmark results were not independently re-run on the review host.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 20038e0ae3d9](https://github.com/bhuvighosh3/AssetOpsBench-watcher/tree/20038e0ae3d93f76c7469f28aa6aaeb4d91a5d5b). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
