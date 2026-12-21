# ops-judge

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Triage tool that decides whether a failed GitHub Actions job should be rerun, escalated to a person or handed to a fixer, using a rules → decision model → LLM → human cascade with optional Jev as the decision-model tier.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/KJLavender/ops-judge) |
| Maintainer | [KJLavender](https://github.com/KJLavender). Independently curated. |
| Format | Python CLI and GitHub Action (MIT) |
| Requirements | Python, a GitHub token for run access, and `TYPESAFE_API_KEY` for the optional Jev tier. |
| License | [MIT](https://github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`judge_core/judges/jev.py`](https://github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/judge_core/judges/jev.py) at the pinned commit. |

## When to use

- You want a calibrated, auditable first-pass call on CI failures instead of rerunning everything.
- You want to see Jev (or a local Kev-4B) used as a cheap middle tier before an LLM.

## How it works

Each failure is reduced to a log excerpt and facts; a regex tier, then a decision model (Jev through `https://api.typesafe.ai/v1/systemone` when `TYPESAFE_API_KEY` is set, or a local Kev-4B), then an LLM, then a human queue. Every decision is written to a SQLite audit log. Integration evidence: [`judge_core/judges/jev.py`](https://github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/judge_core/judges/jev.py).

## Get started

Install the package and run `ops-judge triage` on a public Actions run URL; without a TypeSafe key the Jev tier is skipped.

```sh
git clone https://github.com/KJLavender/ops-judge.git
cd ops-judge
pip install -e .
ops-judge triage <github-actions-run-url>
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/judge_core/judges/jev.py](https://github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/judge_core/judges/jev.py)
- Project README: [github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/README.md](https://github.com/KJLavender/ops-judge/blob/e17fdf864b2ab6d1a6f42924856444fca164711e/README.md)

## Limits and data handling

Log excerpts are sent to TypeSafe when the Jev tier is enabled, and to the configured LLM for unclear cases. Evaluation numbers on 287 failures are the author's own.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit e17fdf864b2a](https://github.com/KJLavender/ops-judge/tree/e17fdf864b2ab6d1a6f42924856444fca164711e). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
