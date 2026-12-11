# Biased-Decisions by Anthus AI (causal counterfactual bias benchmark for fast decision models, with Jev, Laya and Kev engines)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark harness for bias in System 1 decision models used for resume screens, triage and eligibility checks. It edits one protected signal in real text (pronouns, a first or full name, an inserted age) and measures the flip rate and probability shift against a control floor, on Bias in Bios occupation pairs. Every published number replays offline from a committed record. In the README's gender-pronoun table Jev's flip rates range from 0.8% to 4.4%, below Laya's on every task.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AnthusAI/Biased-Decisions) |
| Maintainer | [Anthus AI Solutions](https://github.com/AnthusAI) ([anth.us](https://anth.us)). Independently curated. |
| Format | Python harness + static leaderboard site |
| Requirements | Python 3 for offline replay (`make replay`, `make report`, no engine calls); for new Jev runs, `pip install 'biased-decisions[jev]'` and a TypeSafe key. |
| License | [MIT](https://github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`biased_decisions/engines/jev.py`](https://github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/biased_decisions/engines/jev.py) at the pinned commit. |

## When to use

- Checking how much a decision model's answers move when only a protected attribute changes, before using it to screen people.
- Mismatch: a general fairness certification; results cover the listed tasks and cues only.

## How it works

`biased_decisions/engines/jev.py` (ported from Jev-Flywheel) calls Jev through the official `typesafe-sdk` and records each answer's probabilities; replay and report work from the committed records only. Integration evidence: [`biased_decisions/engines/jev.py`](https://github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/biased_decisions/engines/jev.py).

## Get started

Install and replay the published results offline; no money is spent.

```sh
git clone https://github.com/AnthusAI/Biased-Decisions.git && cd Biased-Decisions
make install
make replay
make report
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (method, results, leaderboard): [github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/README.md](https://github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/README.md)
- Full results: [github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/RESULTS.md](https://github.com/AnthusAI/Biased-Decisions/blob/20a25be52a67c09604bb3cb7614c3f906a891d24/RESULTS.md)
- Write-up: [anth.us/blog/encoding-prejudice/](https://anth.us/blog/encoding-prejudice/)

## Limits and data handling

Results are the maintainers' measurements on Bias in Bios (Jev results are for `jev-1.13.0`); replay was not run on the review host. New live runs spend provider credit.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 20a25be52a67](https://github.com/AnthusAI/Biased-Decisions/tree/20a25be52a67c09604bb3cb7614c3f906a891d24). Inspected the README, LICENSE and `biased_decisions/engines/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
