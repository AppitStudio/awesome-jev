# agent-eval

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Japanese-documented evaluation tool that uses Jev to judge whether Codex review comments are in scope, duplicated or fixed, and compares the results with human judgments.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/y-writings/agent-eval) |
| Maintainer | [y-writings](https://github.com/y-writings). Independently curated. |
| Format | Python CLI |
| Requirements | mise and Node.js; TypeSafe API key in TYPESAFE_API_KEY for live evaluation only. |
| License | [MIT](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/agent_eval/jev.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/jev.py), [src/agent_eval/evaluate.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/evaluate.py) at the pinned commit. |

## When to use

- You want to compare automated review-comment triage with independent human labels.
- You want an evaluation workflow that keeps synthetic and live runs separate.

## How it works

Each audited review comment is paired with the task specification, earlier comments or a diff. Jev 1.16.0 receives separate yes/no questions about whether the evidence is sufficient and whether the criterion is met. Code turns the probabilities into yes, no or unknown and reports agreement and disagreements against human labels. The tool does not comment, approve, resolve or merge on GitHub. Integration evidence: [src/agent_eval/jev.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/jev.py), [src/agent_eval/evaluate.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/evaluate.py) at the pinned commit.

## Get started

Install the toolchain and run the offline synthetic example:

```sh
git clone https://github.com/y-writings/agent-eval.git
cd agent-eval
mise trust
mise install
mise run check

evaluate() {
  mise exec -- uv run --locked --offline python -I -m agent_eval "$@"
}
evaluate dry-run tests/synthetic.jsonl
```

The live command requires an audited file hash, an approval for spending and a key; live requests may incur charges. The mock mode assumes every probability is 0.9 and cannot measure accuracy.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/README.md)
- tests/synthetic.jsonl: [tests/synthetic.jsonl](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/tests/synthetic.jsonl)
- Jev integration: [src/agent_eval/jev.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/jev.py)
- Jev integration: [src/agent_eval/evaluate.py](https://github.com/y-writings/agent-eval/blob/070fea83dfef94722ee4c52a87d7d627f0be30f3/src/agent_eval/evaluate.py)

## Limits and data handling

Only public GitHub review comments are collected, and the user must review them before sending. Missing evidence leaves an axis unknown. Thresholds are those chosen by the author. Live evaluation sends the audited comments and evidence to TypeSafe.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 070fea83dfef](https://github.com/y-writings/agent-eval/tree/070fea83dfef94722ee4c52a87d7d627f0be30f3). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
