# Churn diagnosis by Aatir Abdul Rauf (Claude skill and workflow that scores exit-call transcripts across 9 churn reasons; Jev gives an independent first read)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Workflow for PMs, PMMs and CS leaders that reads churned customers' call transcripts and builds a four-tab Excel scorecard across 9 fixed churn reasons. In the optional first stage Jev returns a probability for each reason without seeing the CRM reason; Claude then checks Jev's top reasons, picks primary and secondary reasons, pulls verbatim quotes and names a fix owner, and a script checks every quote against the transcript. It runs as a Claude Code skill or as copy-paste prompts; without a Jev key Claude scores the reasons and the sheet labels them as estimates.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aatirar/churn-reason-detector) |
| Maintainer | [Aatir Abdul Rauf](https://github.com/aatirar). Independently curated. |
| Format | Claude Code skill plus Python scripts and a copy-paste workflow |
| Requirements | Claude Code (or any Claude chat for the copy-paste route); Python 3; optional TypeSafe API key for the Jev stage. |
| License | [MIT](https://github.com/aatirar/churn-reason-detector/blob/2018a6b15318d2769ce04081e6f27e614b021a88/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`churn-diagnosis/scripts/jev_classify.py`](https://github.com/aatirar/churn-reason-detector/blob/2018a6b15318d2769ce04081e6f27e614b021a88/churn-diagnosis/scripts/jev_classify.py) at the pinned commit. |

## When to use

- Teams with exit-call transcripts who want a reason-level read that does not just repeat the CRM field.
- Mismatch: churn-rate estimates; it only counts the accounts you give it.

## How it works

`churn-diagnosis/scripts/jev_classify.py` sends each transcript to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`) with one question over the 9 reasons and saves the probabilities for Claude's review stage. Integration evidence: [`churn-diagnosis/scripts/jev_classify.py`](https://github.com/aatirar/churn-reason-detector/blob/2018a6b15318d2769ce04081e6f27e614b021a88/churn-diagnosis/scripts/jev_classify.py).

## Get started

Copy the skill into Claude Code, or run the Jev stage directly on a folder of transcripts.

```sh
git clone https://github.com/aatirar/churn-reason-detector.git
export TYPESAFE_API_KEY=...
python3 churn-reason-detector/churn-diagnosis/scripts/jev_classify.py TRANSCRIPT_DIR -o jev_results.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sample workbook (fictional accounts, real Jev output): [github.com/aatirar/churn-reason-detector/blob/main/churn-diagnosis/examples/sample_churn_diagnosis.xlsx](https://github.com/aatirar/churn-reason-detector/blob/main/churn-diagnosis/examples/sample_churn_diagnosis.xlsx)

## Limits and data handling

Transcripts go to TypeSafe (stage 1) and Anthropic (stage 2). The README says close calls under about 0.6 need a person, and the sample workbook uses fictional accounts.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 2018a6b15318](https://github.com/aatirar/churn-reason-detector/tree/2018a6b15318d2769ce04081e6f27e614b021a88). Inspected the README, LICENSE and `churn-diagnosis/scripts/jev_classify.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
