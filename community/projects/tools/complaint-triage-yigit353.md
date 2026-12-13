# Complaint triage test by yigit353 (pre-registered comparison of Jev, Cloudflare decision models and an LLM on 176 real consumer complaints)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

An independent test of small decision models against an LLM on a support-inbox task: route each complaint email to one of 8 teams, rank how likely it is to end in money back, and extract five fields. The emails are rewrites of real 2025 CFPB complaints with answers taken from real outcomes, and the plan was fixed before the first run. It compares Jev 1.13.0, four Clef models, two Clairic extraction models and Claude Haiku, with bootstrap intervals and stated limits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yigit353/complaint-triage-test) |
| Maintainer | [yigit353](https://github.com/yigit353) (Yiğit Bekir Kaya). Independently curated. |
| Format | Benchmark harness and results (Python, standard library) |
| Requirements | Python 3; `TYPESAFE_API_KEY` for the Jev runs, a Cloudflare account and token for Workers AI models, and the `claude` CLI for the baseline. |
| License | [MIT](https://github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Independent benchmark; the catalog doesn't endorse its numbers. |
| Jev evidence | [`models.py`](https://github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/models.py) at the pinned commit. |

## When to use

- Teams weighing a decision model against a small LLM for ticket routing who want a transparent, re-runnable comparison on real outcomes.
- Mismatch: general claims about any model; it's one task, 176 emails, with most differences between the Clef models inside the intervals.

## How it works

`models.py` sends each email to `https://api.typesafe.ai/v1/systemone` with one `choice` question (team) and one `noul` question (money back) in a single request; `score.py` computes accuracy, AUC and bootstrap intervals into `results/summary.md`. Integration evidence: [`models.py`](https://github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/models.py).

## Get started

Put the keys in `.env`, run a setup, then score.

```sh
python3 run.py --setup jev --task decide
python3 score.py   # writes results/summary.md
python3 score.py --selftest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Pre-registered plan: [github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/PLAN.md](https://github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/PLAN.md)
- Results summary: [github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/results/summary.md](https://github.com/yigit353/complaint-triage-test/blob/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a/results/summary.md)

## Limits and data handling

Results are the author's measurements on one task and sample; the Cloudflare models ran once and Jev and Haiku three times. Real complaint stories may appear in some models' training data. Live runs send complaint text to each provider. The catalog page repeats no figures; see the repository for results and caveats.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 2a14633202bf](https://github.com/yigit353/complaint-triage-test/tree/2a14633202bf6b3f63c2beb1c40040a17a6bfd8a). Inspected the README, LICENSE and `models.py` at the pinned commit; nothing was installed or run on the review host. The author is an independent academic, not a model vendor. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
