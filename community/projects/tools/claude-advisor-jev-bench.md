# claude-advisor-jev-bench by Hemanth Kumar Reddy Malle (a pre-registered benchmark of 28 Claude set-ups with and without Jev and Anthropic's advisor tool)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A pre-registered benchmark of Claude models (Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.2) across nine steps of software work: each model alone, with an `ask_jev` tool, with Anthropic's advisor tool, or with both, graded by exact automatic checks. The plan, prompts, task set and harness are published; so far only plumbing and sizing data are committed, and results are to follow.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mhkr9100/claude-advisor-jev-bench) |
| Maintainer | [Hemanth Kumar Reddy Malle (mhkr9100)](https://github.com/mhkr9100). Independently curated. |
| Format | Python harness + task set + data |
| Requirements | Python; Anthropic and TypeSafe API keys for live runs. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`harness/jev.py`](https://github.com/mhkr9100/claude-advisor-jev-bench/blob/6f6e93547e7945978973abd76cef1e72f5de60dc/harness/jev.py) at the pinned commit. |

## When to use

- Researchers asking whether a cheap decision tool helps frontier coding models, with a pre-registered design.
- Mismatch: finished results; only plumbing data is in the repo so far.

## How it works

`harness/jev.py` forwards each `ask_jev` tool call from the Claude model to `POST /v1/systemone` (`jev-1.14.0`) and meters its cost; the result goes back to the model as the tool output. Integration evidence: [`harness/jev.py`](https://github.com/mhkr9100/claude-advisor-jev-bench/blob/6f6e93547e7945978973abd76cef1e72f5de60dc/harness/jev.py).

## Get started

Run the offline harness test with the mock backend.

```sh
git clone https://github.com/mhkr9100/claude-advisor-jev-bench && cd claude-advisor-jev-bench
python -m scripts.validate_checks
python -m harness.runner --backend mock --data-dir /tmp/d --work-dir /tmp/w
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Pre-registration plan: [github.com/mhkr9100/claude-advisor-jev-bench/blob/6f6e93547e7945978973abd76cef1e72f5de60dc/PLAN.md](https://github.com/mhkr9100/claude-advisor-jev-bench/blob/6f6e93547e7945978973abd76cef1e72f5de60dc/PLAN.md)

## Limits and data handling

Task content goes to Anthropic and TypeSafe on live runs. Results not yet published. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 6f6e93547e79](https://github.com/mhkr9100/claude-advisor-jev-bench/tree/6f6e93547e7945978973abd76cef1e72f5de60dc). Inspected the README, licence status (no licence file) and `harness/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
