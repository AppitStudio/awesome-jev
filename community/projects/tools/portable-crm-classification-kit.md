# Portable CRM Classification Kit by Yuval Yeret (lead enrichment and ICP screening: scripts, then a bounded Claude Haiku or Jev classifier, then LLM review)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

CRM-agnostic toolkit for lead enrichment, ICP screening and MQL/SQL separation from CSV exports (HubSpot, Salesforce or spreadsheets). It runs a three-tier funnel: scripts filter work emails and fetch public homepage text through an SSRF-safe client, a bounded classifier answers your ICP questions (Claude Haiku via Claude Code or the Anthropic API, or Jev with `--engine jev`), and only uncertain records go to an LLM review step. Jev is one of three classifier backends.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yyeret/portable-crm-classification-kit) |
| Maintainer | [Yuval Yeret](https://github.com/yyeret). Independently curated. |
| Format | Python CLI scripts |
| Requirements | Python 3.10+, PyYAML, and one backend: Claude Code login, an Anthropic API key, or a TypeSafe token (`JEV_API_TOKEN`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`tools/jev_client.py`](https://github.com/yyeret/portable-crm-classification-kit/blob/96e1dfe45728a0e316e2de77d47b2233ec47d037/tools/jev_client.py) at the pinned commit. |

## When to use

- Small sales or marketing teams screening leads from CSV exports.
- Mismatch: live CRM sync; it works on exports.

## How it works

`tools/jev_client.py` posts each lead's enriched record and the ICP questions from `config/icp_questions.yaml` to `https://api.typesafe.ai/v1/systemone` when `--engine jev` is chosen, then gates on confidence. Integration evidence: [`tools/jev_client.py`](https://github.com/yyeret/portable-crm-classification-kit/blob/96e1dfe45728a0e316e2de77d47b2233ec47d037/tools/jev_client.py).

## Get started

Install the requirements and run the classifier on a CSV export with the Jev engine.

```sh
git clone https://github.com/yyeret/portable-crm-classification-kit && cd portable-crm-classification-kit
pip install -r requirements.txt
export JEV_API_TOKEN=...
python3 tools/classify_leads.py --engine jev   # see README for input/output flags
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Funnel overview: [github.com/yyeret/portable-crm-classification-kit#readme](https://github.com/yyeret/portable-crm-classification-kit#readme)

## Limits and data handling

Lead records and fetched homepage text are sent to the chosen classifier provider. The default engine is Claude Haiku, not Jev. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 96e1dfe45728](https://github.com/yyeret/portable-crm-classification-kit/tree/96e1dfe45728a0e316e2de77d47b2233ec47d037). Inspected the README, licence status (no licence file) and `tools/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
