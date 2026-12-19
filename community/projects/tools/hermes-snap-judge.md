# hermes-snap-judge

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hermes Agent plugin that answers smart-approval shell guard prompts with a confidence-gated `choice` verdict from SubQ Snap (default) or TypeSafe Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/openCoreEMR/hermes-snap-judge) |
| Maintainer | [openCoreEMR](https://github.com/openCoreEMR). Independently curated. |
| Format | Hermes Agent Python model-provider plugin (Apache-2.0) |
| Requirements | Hermes Agent (`approvals.mode: smart`), Python 3.10+, and a SubQ Snap (default) or TypeSafe Jev API key. |
| License | [Apache-2.0](https://github.com/openCoreEMR/hermes-snap-judge/blob/d2f72b7527f75b739e3866c9df8f84540e34b445/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`judge.py`](https://github.com/openCoreEMR/hermes-snap-judge/blob/d2f72b7527f75b739e3866c9df8f84540e34b445/judge.py) at the pinned commit. |

## When to use

- You run Hermes Agent with `approvals.mode: smart` and want typed `approve` / `deny` / `escalate` decisions with a confidence floor instead of a one-word chat LLM.
- You want to switch Hermes smart-approval verdicts between SubQ Snap (default) and TypeSafe Jev over `POST /v1/systemone`.

## How it works

Intercepts Hermes's auxiliary smart-approval prompt, extracts the flagged shell command and guard reason into structured state, posts a `choice` request to `POST /v1/systemone` (`judge.py`), and holds low-confidence `approve` verdicts as escalations. Integration evidence: [`judge.py`](https://github.com/openCoreEMR/hermes-snap-judge/blob/d2f72b7527f75b739e3866c9df8f84540e34b445/judge.py).

## Get started

Clone the repository, install into your Hermes Agent plugins configuration, and configure SubQ Snap or TypeSafe Jev credentials.

```sh
git clone https://github.com/openCoreEMR/hermes-snap-judge.git
cd hermes-snap-judge
pytest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- System One choice verdict and confidence gate: [github.com/openCoreEMR/hermes-snap-judge/blob/d2f72b7527f75b739e3866c9df8f84540e34b445/judge.py](https://github.com/openCoreEMR/hermes-snap-judge/blob/d2f72b7527f75b739e3866c9df8f84540e34b445/judge.py)

## Limits and data handling

SubQ Snap is the default backend; TypeSafe Jev is a supported alternative configured via base URL, model, and API key. Flagged shell commands are sent to the configured decision API.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit d2f72b7527f7](https://github.com/openCoreEMR/hermes-snap-judge/tree/d2f72b7527f75b739e3866c9df8f84540e34b445). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
