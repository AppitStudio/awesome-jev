# Jev CVSS framing-robustness pilot by argentii (does rewording a CVE description change Jev's CVSS v3.1 rating?)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Course research pilot that asks Jev (`jev-1.14.0`) for each CVSS v3.1 base metric of real CVEs as eight Choice questions per call, then compares the computed score with NVD's. It measures noise on identical input (eight repeats per CVE), then whether hand-written rewordings that keep the technical facts move the ratings. Includes the CVE fetch and selection scripts, a Gemini rewording prompt, logged runs, a written pilot report and a small local web app for browsing results.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment) |
| Maintainer | [argentii](https://github.com/argentii). Independently curated. |
| Format | Python research scripts + local web viewer |
| Requirements | Python 3.11+; a TypeSafe API key; a Gemini key only to generate rewordings; an optional NVD API key. |
| License | [MIT](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/blob/d64a0d875df7b690e019b26256893f75b0e14280/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pilot/jev_client.py`](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/blob/d64a0d875df7b690e019b26256893f75b0e14280/pilot/jev_client.py) at the pinned commit. |

## When to use

- Security teams curious how stable Jev's severity judgments are before using them for triage.
- Mismatch: production CVSS scoring; this is a small pilot.

## How it works

`pilot/jev_client.py` calls Jev through `TypeSafeClient` from `typesafe-sdk` with the questions in `pilot/questions.py`; `pilot/score.py` computes the official CVSS score from the chosen metrics. Integration evidence: [`pilot/jev_client.py`](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/blob/d64a0d875df7b690e019b26256893f75b0e14280/pilot/jev_client.py).

## Get started

Install the requirements, store your keys with the setup script and run the noise test.

```sh
git clone https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment jev-cvss && cd jev-cvss
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
./setup_keys.sh
.venv/bin/python pilot/run_noise.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Pilot report: [github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/blob/main/pilot_report.md](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/blob/main/pilot_report.md)

## Limits and data handling

CVE descriptions go to TypeSafe, and to Google when generating rewordings. Fifteen CVEs in the pilot report; the author's own runs.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit d64a0d875df7](https://github.com/argentii/CMSC_491_691_AI_Based_Vulerability_Severity_Assesment/tree/d64a0d875df7b690e019b26256893f75b0e14280). Inspected the README, LICENSE and `pilot/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
