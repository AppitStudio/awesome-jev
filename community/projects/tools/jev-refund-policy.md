# Jev and a refund policy by Ritza (five ways to get Jev to decide refund requests like a support team, with data and cached answers)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Data, code and results comparing five ways to get Jev to decide refund requests on 1,600 generated emails with known facts: the bare question (59.6% correct), policy in the request (91.1%), fifteen policy questions with the policy in code (93.1%), the same questions plus CatBoost on 600 labels (95.8%), and question-writing loops. Every Jev answer is cached, so results replay without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ritza-co/jev-refund-policy) |
| Maintainer | [Ritza](https://github.com/ritza-co). Independently curated. |
| Format | Python study repository (code, data, results, cached answers) |
| Requirements | Python 3; the cached answers from the `cache-2026-12-15` release for replay. New Jev calls need `TYPESAFE_API_KEY` and an explicit `JEV_BUDGET_USD`. New question-writing runs also use Claude Code (`claude -p`). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`common.py`](https://github.com/ritza-co/jev-refund-policy/blob/8a80910f18c4782c171e2a147cfc6efb9ff13e2f/common.py) at the pinned commit. |

## When to use

- You are writing a policy into Jev requests and want evidence on whether to put the policy in the prompt or in code.
- Mismatch: if you need a library; this is a reproducible study.

## How it works

`common.py` calls Jev through the TypeSafe provider in `dspy` with a spend meter, and every answer is cached by request. The study scripts score each approach exactly against the generated facts. Claude only writes candidate questions in the Autoresearch and side-question runs; Jev answers every decision. Integration evidence: [`common.py`](https://github.com/ritza-co/jev-refund-policy/blob/8a80910f18c4782c171e2a147cfc6efb9ff13e2f/common.py).

## Get started

Create a virtualenv, unpack the cached answers from the release, and replay the results with no spend.

```sh
git clone https://github.com/ritza-co/jev-refund-policy && cd jev-refund-policy
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
# download cache.tar.gz from the cache-2026-12-15 release and unpack here
.venv/bin/python benchmark.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Cached answers release: [github.com/ritza-co/jev-refund-policy/releases/tag/cache-2026-12-15](https://github.com/ritza-co/jev-refund-policy/releases/tag/cache-2026-12-15)
- Same maintainer: [HN Jev Sorter](hn-jev-sorter.md)

## Limits and data handling

Synthetic emails written by an LLM; the results are the authors' and were not re-run by this catalog. No LICENSE file, so no open-source license is granted. `JEV_BUDGET_USD` defaults to 0, which blocks new spend.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 8a80910f18c4](https://github.com/ritza-co/jev-refund-policy/tree/8a80910f18c4782c171e2a147cfc6efb9ff13e2f). Inspected the README, repository root (no LICENSE file) and `common.py` at the pinned commit; the replay was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
