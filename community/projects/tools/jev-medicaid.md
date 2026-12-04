# Medicaid Caseworker Triage by Brahma P Sen (a staged benchmark of Jev against GPT-4o-mini on prioritising synthetic Medicaid cases)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark that has Jev and GPT-4o-mini sort synthetic Maryland Medicaid application and renewal narratives into P1 urgent, P2 priority and P3 routine for caseworker review, with a frozen rubric, a synthetic case generator, staged runs and an error analysis of cases Jev moved from P2 to P3. It supports review prioritisation only; eligibility decisions are out of scope.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/brahmapsen/jev-medicaid) |
| Maintainer | [Brahma P Sen (brahmapsen)](https://github.com/brahmapsen). Independently curated. |
| Format | Python benchmark + FastAPI app |
| Requirements | Python with uv; a TypeSafe API key (and an OpenAI key for the baseline) for live runs. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/run_stage3b.py`](https://github.com/brahmapsen/jev-medicaid/blob/d7c7d2ff8915bdf63fcd060b8cf9e5767204ff0b/scripts/run_stage3b.py) at the pinned commit. |

## When to use

- Public-sector and health-tech teams studying whether a decision model can triage caseworker queues.
- Mismatch: eligibility decisions or real case data; all cases are synthetic.

## How it works

`scripts/run_stage3b.py` uses `TypeSafeClient` and `Choice` from `typesafe-sdk` to ask Jev for each case's priority with the frozen prompts in `benchmark/stage3b/`; later stages analyse the saved predictions. Integration evidence: [`scripts/run_stage3b.py`](https://github.com/brahmapsen/jev-medicaid/blob/d7c7d2ff8915bdf63fcd060b8cf9e5767204ff0b/scripts/run_stage3b.py).

## Get started

Install with uv and read the staged benchmark artifacts; live runs need keys.

```sh
git clone https://github.com/brahmapsen/jev-medicaid && cd jev-medicaid
uv sync
uv run python scripts/run_stage3b.py   # needs TYPESAFE_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- P2-to-P3 diagnosis: [github.com/brahmapsen/jev-medicaid/blob/d7c7d2ff8915bdf63fcd060b8cf9e5767204ff0b/benchmark/stage3f/jev_p2_p3_diagnosis/v1.0.0/root_cause_summary.md](https://github.com/brahmapsen/jev-medicaid/blob/d7c7d2ff8915bdf63fcd060b8cf9e5767204ff0b/benchmark/stage3f/jev_p2_p3_diagnosis/v1.0.0/root_cause_summary.md)

## Limits and data handling

Synthetic case narratives go to TypeSafe and OpenAI. Results are the author's own. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit d7c7d2ff8915](https://github.com/brahmapsen/jev-medicaid/tree/d7c7d2ff8915bdf63fcd060b8cf9e5767204ff0b). Inspected the README, licence status (no licence file) and `scripts/run_stage3b.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
