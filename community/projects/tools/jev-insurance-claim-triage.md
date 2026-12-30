# Jev insurance claim triage

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Python proof of concept that asks Jev about newly reported insurance claims and routes them with deterministic, confidence-based rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sureshmanem/typesafe_jev_poc) |
| Maintainer | [sureshmanem](https://github.com/sureshmanem). Independently curated. |
| Format | CLI proof of concept (Python) |
| Requirements | Python 3.10+; optional TypeSafe or OpenRouter API key; optional Anthropic key for briefings. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [claims_triage/pipeline.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/pipeline.py), [claims_triage/policy.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/policy.py), [claims_triage/response.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/response.py) at the pinned commit. |

## When to use

- You want to learn how to separate model judgments from business routing rules.
- You need an insurance-domain example with an offline mode for inspecting requests.

## How it works

Each claim's narrative and policy coverages are sent with questions about claim type, severity, distress, injury, coverage and fraud indicators. A typed response model rejects missing or wrongly typed answers. Plain Python combines those answers with facts such as policy age and routes the claim to fast tracking or one of several review queues. With no key, a clearly labeled keyword-based simulator stands in for the model. Integration evidence: [claims_triage/pipeline.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/pipeline.py), [claims_triage/policy.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/policy.py), [claims_triage/response.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/response.py) at the pinned commit.

## Get started

```sh
git clone https://github.com/sureshmanem/typesafe_jev_poc.git
cd typesafe_jev_poc
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/python -m claims_triage --explain C-1003
```

Run without keys first to use the offline simulator. To use live Jev, copy .env.example to .env and add TYPESAFE_API_KEY.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/README.md)
- Jev integration: [claims_triage/pipeline.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/pipeline.py)
- Jev integration: [claims_triage/policy.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/policy.py)
- Jev integration: [claims_triage/response.py](https://github.com/sureshmanem/typesafe_jev_poc/blob/5b1a1d0b09ea974649506d12b2b79f0019798346/claims_triage/response.py)

## Limits and data handling

A learning proof of concept, not a system for making actual insurance decisions. Live calls send claim narratives and coverage details to TypeSafe or OpenRouter and may incur charges. Simulator output does not measure Jev accuracy.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 5b1a1d0b09ea](https://github.com/sureshmanem/typesafe_jev_poc/tree/5b1a1d0b09ea974649506d12b2b79f0019798346). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
