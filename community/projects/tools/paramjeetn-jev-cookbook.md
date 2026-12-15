# Jev Cookbook by paramjeetn (10 runnable Python examples, composition patterns and a 120+ use-case list for Choice, Score and Noul)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A beginner-friendly cookbook: a console walkthrough, a no-SDK quickstart, and 10 small Python examples (support triage, guardrails, DOM navigation, model routing, moderation, incident routing, contract scanning, fraud checks and more), plus notes on theory, patterns and a long list of use-case ideas.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/paramjeetn/jev-cookbook) |
| Maintainer | [paramjeetn](https://github.com/paramjeetn). Independently curated. |
| Format | Python examples and Markdown guides |
| Requirements | Python 3 with `requests` and `python-dotenv`. `TYPESAFE_API_KEY` (or `OPENROUTER_API_KEY`) in `.env`. |
| License | [MIT](https://github.com/paramjeetn/jev-cookbook/blob/7d5cae66c36c7f24846e29a1807276a1ccaccce4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`quickstart.py`](https://github.com/paramjeetn/jev-cookbook/blob/7d5cae66c36c7f24846e29a1807276a1ccaccce4/quickstart.py) at the pinned commit. |

## When to use

- You are new to Jev and want copy-paste examples across many domains.
- Mismatch: production code; the healthcare, legal and fraud examples are demos, not validated decision systems.

## How it works

`quickstart.py` posts a state and typed questions to TypeSafe's System One API (`api.typesafe.ai/v1/systemone`, `jev-1.13.0`), or to OpenRouter's `typesafe/jev-latest` when only an OpenRouter key is set. Each example folder follows the same pattern. Integration evidence: [`quickstart.py`](https://github.com/paramjeetn/jev-cookbook/blob/7d5cae66c36c7f24846e29a1807276a1ccaccce4/quickstart.py).

## Get started

Set a key in `.env`, run the quickstart, then open any example folder.

```sh
git clone https://github.com/paramjeetn/jev-cookbook.git
cd jev-cookbook
pip install requests python-dotenv
python quickstart.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Examples folder: [github.com/paramjeetn/jev-cookbook/tree/7d5cae66c36c7f24846e29a1807276a1ccaccce4/examples](https://github.com/paramjeetn/jev-cookbook/tree/7d5cae66c36c7f24846e29a1807276a1ccaccce4/examples)
- Use-case list: [github.com/paramjeetn/jev-cookbook/blob/7d5cae66c36c7f24846e29a1807276a1ccaccce4/USE_CASES.md](https://github.com/paramjeetn/jev-cookbook/blob/7d5cae66c36c7f24846e29a1807276a1ccaccce4/USE_CASES.md)

## Limits and data handling

Pinned to `jev-1.13.0`; newer model versions may answer differently. Example inputs are sent to TypeSafe or OpenRouter. Last updated 2026-09-22. Healthcare, legal, trading and fraud examples need human review before any real use.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 7d5cae66c36c](https://github.com/paramjeetn/jev-cookbook/tree/7d5cae66c36c7f24846e29a1807276a1ccaccce4). Inspected the README, LICENSE status and `quickstart.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
