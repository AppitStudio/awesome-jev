# Calibrated Ad Hook Grader by watchmeship (a zero-dependency Python kit that ranks 50–100+ e-commerce ad hooks with Jev through forced quartiles and head-to-head matchups)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A standard-library Python starter kit for ranking ad hooks without the score inflation of asking a chat model for 1–10 ratings. Stage A splits hooks into batches of 10 and forces relative quartile picks on scroll-stopping attention and conversion pull, plus a psychological-driver label; Stage B runs pairwise forced-choice round-robins over the top 25. Three hidden control hooks (strong, mid, flat) gate the run, and if Jev doesn't order them correctly the run is flagged `UNTRUSTWORTHY` and exits with an error. Includes an agent setup guide and an interactive setup script.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/watchmeship/jev-hook-grader) |
| Maintainer | [watchmeship](https://github.com/watchmeship). Independently curated. |
| Format | Python CLI (standard library only) |
| Requirements | Python 3.9+ and a TypeSafe key (`TYPESAFE_API_KEY`, model `jev-latest`), or any local `/v1/systemone` server via `--base-url` and `--model`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`grade_hooks.py`](https://github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/grade_hooks.py) at the pinned commit. |

## When to use

- E-commerce teams shortlisting ad hooks for a Meta test batch from dozens of drafts.
- Mismatch: predicting real ad performance; the ranking is a model judgment to test, not a result.

## How it works

`grade_hooks.py` packs batches and pairwise matchups (40 pairs per request) into `/v1/systemone` requests to `https://api.typesafe.ai` and checks the control-hook gates before writing `hooks_scores.json`; `constants.py` holds the audience, controls and driver criteria. Integration evidence: [`grade_hooks.py`](https://github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/grade_hooks.py).

## Get started

Do a dry run to check payloads without spending credits, then run it against hosted Jev.

```sh
git clone https://github.com/watchmeship/jev-hook-grader
cd jev-hook-grader
python3 grade_hooks.py --input sample_hooks.json --dry-run
export TYPESAFE_API_KEY=...
python3 grade_hooks.py --input sample_hooks.json --output hooks_scores.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Manual guide: [github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/GUIDE.md](https://github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/GUIDE.md)
- Agent setup: [github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/AGENT_SETUP.md](https://github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/AGENT_SETUP.md)
- Sample hooks: [github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/sample_hooks.json](https://github.com/watchmeship/jev-hook-grader/blob/8ab399a7c1b2291f81211604e9d813b4707da124/sample_hooks.json)

## Limits and data handling

Hook text and your audience description are sent to TypeSafe. Rankings depend on the control hooks you write; there are no published accuracy figures. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 8ab399a7c1b2](https://github.com/watchmeship/jev-hook-grader/tree/8ab399a7c1b2291f81211604e9d813b4707da124). Inspected the README, the repository root (no licence file), `grade_hooks.py` and `constants.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
