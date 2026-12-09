# system_one_explanability by leejisabella (research on whether reasoning models that review or explain Jev's decisions accept its mistakes)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A research repository with a Python harness, pre-registered experiments and write-ups on explaining and reviewing a System One model's decisions. In the cascade experiments Jev labels Civil Comments and WildGuard items first and an open-weight reasoning model (gpt-oss-20b) reviews each label. The authors report that the reviewer accepts far more of Jev's wrong labels than random wrong labels (60% vs. 22% on Civil Comments), mostly because their errors fall on the same hard items, that the cascade costs 22–46% more reasoning tokens without beating the better single model, and that post-training the reviewer with SFT or DPO did not fix it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/leejisabella/system_one_explanability) |
| Maintainer | [leejisabella](https://github.com/leejisabella) (commits by Alice Guo). Independently curated. |
| Format | Research harness + write-ups (Python, uv) |
| Requirements | Python 3.11+ and uv. Offline tests need no keys; live runs need `TYPESAFE_API_KEY` (and AWS Bedrock for the reviewer models) and run under per-provider cost caps. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/sysone/clients/typesafe.py`](https://github.com/leejisabella/system_one_explanability/blob/3caf234716ab728f68c12fbf75b64814da546c76/src/sysone/clients/typesafe.py) at the pinned commit. |

## When to use

- Anyone putting an LLM reviewer or explainer behind Jev and assuming it will catch Jev's errors.
- Mismatch: a reusable library; this is ongoing research with project-specific code.

## How it works

`src/sysone/clients/typesafe.py` posts state and typed questions to `https://api.typesafe.ai/v1/systemone`, records the exact model version that answered, and goes through a cost guard; the experiment modules under `src/sysone/experiments/` and the analyses under `research_analyses/` produce the reported numbers. Integration evidence: [`src/sysone/clients/typesafe.py`](https://github.com/leejisabella/system_one_explanability/blob/3caf234716ab728f68c12fbf75b64814da546c76/src/sysone/clients/typesafe.py).

## Get started

Install with uv and run the offline tests; start with `STATUS.md` for the current state.

```sh
git clone https://github.com/leejisabella/system_one_explanability
cd system_one_explanability
uv sync
uv run pytest
uv run python scripts/smoke_test.py jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Status: [github.com/leejisabella/system_one_explanability/blob/3caf234716ab728f68c12fbf75b64814da546c76/STATUS.md](https://github.com/leejisabella/system_one_explanability/blob/3caf234716ab728f68c12fbf75b64814da546c76/STATUS.md)
- E.101 pilot: [github.com/leejisabella/system_one_explanability/tree/3caf234716ab728f68c12fbf75b64814da546c76/research_analyses/E101_pilot](https://github.com/leejisabella/system_one_explanability/tree/3caf234716ab728f68c12fbf75b64814da546c76/research_analyses/E101_pilot)
- E.102: [github.com/leejisabella/system_one_explanability/tree/3caf234716ab728f68c12fbf75b64814da546c76/research_analyses/E102](https://github.com/leejisabella/system_one_explanability/tree/3caf234716ab728f68c12fbf75b64814da546c76/research_analyses/E102)

## Limits and data handling

Work in progress: `STATUS.md` says Part 2's strategy is back at the drawing board. Results are the authors' own on public datasets (Civil Comments, WildGuard) and were not reproduced on the review host; some datasets contain harmful text. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 3caf234716ab](https://github.com/leejisabella/system_one_explanability/tree/3caf234716ab728f68c12fbf75b64814da546c76). Inspected the README, the repository root (no licence file) and `src/sysone/clients/typesafe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
