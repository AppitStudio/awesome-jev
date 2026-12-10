# adsaudit by TJ Kim (competitor ad intelligence: collect public LinkedIn, Meta, Google and ChatGPT ads and let Jev grade every element)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A work-in-progress CLI that collects competitors' public ads from ad libraries, describes each creative, checks the landing page it points to, and has Jev make typed judgments on every element using question packs. Includes cost estimates before any run, a browser review page to confirm or correct judgments, an agreement and calibration report, CSV export and an offline HTML dashboard. A demo workspace with 60 synthetic ads runs end to end without keys in dry-run mode.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tjkimcloud/jev-ads-audit) |
| Maintainer | [TJ Kim (tjkimcloud)](https://github.com/tjkimcloud). Independently curated. |
| Format | Python CLI (uv) |
| Requirements | Python with uv and gitleaks (the commit hooks require it). For judging, a TypeSafe or OpenRouter key; collection needs a paid Apify token. |
| License | [MIT](https://github.com/tjkimcloud/jev-ads-audit/blob/7544c624645f972b4a48ff062986223466081705/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`adsaudit/judge/client.py`](https://github.com/tjkimcloud/jev-ads-audit/blob/7544c624645f972b4a48ff062986223466081705/adsaudit/judge/client.py) at the pinned commit. |

## When to use

- Marketing teams sorting and comparing competitors' public ad creatives with consistent, reviewable judgments.
- Mismatch: a finished SaaS; the README marks it as a work in progress.

## How it works

`adsaudit/judge/client.py` sends the same request shape to TypeSafe (`https://api.typesafe.ai/v1/systemone`, pinned to `jev-1.13.0`) or OpenRouter's decisions endpoint (`typesafe/jev-1.13`), with disk caching, retries on transient errors and a check that the answers match the questions asked. Integration evidence: [`adsaudit/judge/client.py`](https://github.com/tjkimcloud/jev-ads-audit/blob/7544c624645f972b4a48ff062986223466081705/adsaudit/judge/client.py).

## Get started

Create the demo workspace and run the pipeline in dry-run mode; add a Jev key to judge the synthetic ads for real.

```sh
git clone https://github.com/tjkimcloud/jev-ads-audit && cd jev-ads-audit
uv sync && sh scripts/install-hooks.sh
uv run adsaudit init acme --demo
uv run adsaudit -w workspaces/acme run --stages normalize,elements,judge --dry-run
uv run adsaudit -w workspaces/acme dashboard
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (commands, collection, costs): [github.com/tjkimcloud/jev-ads-audit/blob/7544c624645f972b4a48ff062986223466081705/README.md](https://github.com/tjkimcloud/jev-ads-audit/blob/7544c624645f972b4a48ff062986223466081705/README.md)
- Question packs: [github.com/tjkimcloud/jev-ads-audit/tree/7544c624645f972b4a48ff062986223466081705/adsaudit/question_packs](https://github.com/tjkimcloud/jev-ads-audit/tree/7544c624645f972b4a48ff062986223466081705/adsaudit/question_packs)

## Limits and data handling

Work in progress (build B1). Ad text, creative descriptions and landing-page content are sent to Jev; collection goes through third-party Apify actors with their own costs and terms, and you are responsible for each source's terms of service. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 7544c624645f](https://github.com/tjkimcloud/jev-ads-audit/tree/7544c624645f972b4a48ff062986223466081705). Inspected the README, LICENSE and `adsaudit/judge/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
