# Is Jev a General-Purpose Decision Model for Agent Workflows? by Zheng Wu et al. (cross-domain evaluation code for Jev as an agent's System 1 decision node)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Evaluation code and released data for a research study on when an agent can hand its next decision to Jev. Reasoning and tools prepare the evidence, then Jev answers one typed question: which skill to call (88 candidates), whether to search or answer, GUI action choice, dialogue response and feedback, molecular property screening, and the first action of an embodied plan. The README's headline finding: 85.17% skill-selection accuracy at 0.91 s on average, but only 55.4% when choosing the first of six robot actions. A validate-only mode checks the downloaded data with no API key; live runs need a TypeSafe key (some domains use AI Gateway or OpenRouter).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Wuzheng02/Jev-Agent-Workflows) |
| Maintainer | [Zheng Wu (Wuzheng02)](https://github.com/Wuzheng02) and co-authors. Independently curated. |
| Format | Python scripts (`evaluate.py`) + Hugging Face dataset |
| Requirements | Python 3.11+; a TypeSafe API key for most domains (AI Gateway or OpenRouter keys for the dialogue and embodied runs). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`code/skill_domain.py`](https://github.com/Wuzheng02/Jev-Agent-Workflows/blob/0200b8a1825604965322d80ba39f1a8bbe494b03/code/skill_domain.py) at the pinned commit. |

## When to use

- Agent builders deciding which workflow decisions are safe to delegate to Jev.
- Mismatch: a reusable library; these are research runners for the paper's six domains.

## How it works

Each domain runner, for example `code/skill_domain.py`, posts the prepared evidence and a typed question to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0` and scores the answers against the released labels. Integration evidence: [`code/skill_domain.py`](https://github.com/Wuzheng02/Jev-Agent-Workflows/blob/0200b8a1825604965322d80ba39f1a8bbe494b03/code/skill_domain.py).

## Get started

Validate the GUI set offline, then run a few live calls.

```sh
git clone https://github.com/Wuzheng02/Jev-Agent-Workflows && cd Jev-Agent-Workflows
python -m pip install -r requirements.txt
python evaluate.py gui --validate-only
export TYPESAFE_API_KEY=...
python evaluate.py gui --limit 5 --log gui-five.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dataset: [huggingface.co/datasets/wuuuuuz/Jev-Agent-Workflows](https://huggingface.co/datasets/wuuuuuz/Jev-Agent-Workflows)

## Limits and data handling

Released evaluation inputs go to TypeSafe (or the other named providers). The README notes scores can drift when a provider updates a model alias, and one dialogue subset needed for the paper's human-reference score is not released. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 0200b8a18256](https://github.com/Wuzheng02/Jev-Agent-Workflows/tree/0200b8a1825604965322d80ba39f1a8bbe494b03). Inspected the README, licence status (no licence file) and `code/skill_domain.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
