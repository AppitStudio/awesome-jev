# CNKI Literature Research skill by SeaWork Labs (agent skill for searching and screening CNKI papers, with optional paid Jev pre-screening that is off by default)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Chinese all-in-one agent skill with 13 modules for CNKI (China National Knowledge Infrastructure) research: basic and advanced search, result parsing, paging, paper details, journal browsing, downloads you are authorized for, citation export, screening, evidence tables and a resumable task ledger. An optional Jev module, disabled by default, asks atomic Noul questions about each paper's title and abstract only; `shadow` mode records Jev beside the normal review and `assist` mode uses it, with a local call limit and a cost estimate.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/SeaWork-Labs/cnki-skills) |
| Maintainer | [SeaWork Labs](https://github.com/SeaWork-Labs) (skill author longkou1988). Independently curated. |
| Format | Agent skill (Markdown modules plus Python scripts) |
| Requirements | An agent that loads skills and an authorized browser session for CNKI; Python 3.9+; a TypeSafe API key only if you enable the Jev module. |
| License | [MIT](https://github.com/SeaWork-Labs/cnki-skills/blob/a5b6d7e6aae02a481c7ddf5f5d768f64ec116fde/skills/cnki-skills/payload/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/cnki-skills/payload/scripts/decide.py`](https://github.com/SeaWork-Labs/cnki-skills/blob/a5b6d7e6aae02a481c7ddf5f5d768f64ec116fde/skills/cnki-skills/payload/scripts/decide.py) at the pinned commit. |

## When to use

- Researchers who screen many CNKI results and want an optional, auditable first read on inclusion criteria.
- Mismatch: full-text judgments; only titles and abstracts go to Jev, and missing abstracts go back to manual review.

## How it works

`skills/cnki-skills/payload/scripts/decide.py` validates the config, builds Noul questions from the screening criteria and posts title and abstract to `https://api.typesafe.ai/v1/systemone`, caching results in a `.jev.sqlite` file beside the task. Integration evidence: [`skills/cnki-skills/payload/scripts/decide.py`](https://github.com/SeaWork-Labs/cnki-skills/blob/a5b6d7e6aae02a481c7ddf5f5d768f64ec116fde/skills/cnki-skills/payload/scripts/decide.py).

## Get started

Install the skill package in your agent, then turn on the Jev module from the disabled example config if you want it.

```sh
git clone https://github.com/SeaWork-Labs/cnki-skills
# install skills/cnki-skills/payload as a skill in your agent
# optional: copy references/cnki-jev-config.example.json, set mode to shadow or assist
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev module guide (Chinese): [github.com/SeaWork-Labs/cnki-skills/blob/main/skills/cnki-skills/payload/references/cnki-jev.md](https://github.com/SeaWork-Labs/cnki-skills/blob/main/skills/cnki-skills/payload/references/cnki-jev.md)

## Limits and data handling

With Jev enabled, titles and abstracts go to TypeSafe and calls are billed; the USD budget is a local estimate, not a provider cap. Downloads depend on your own CNKI access.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit a5b6d7e6aae0](https://github.com/SeaWork-Labs/cnki-skills/tree/a5b6d7e6aae02a481c7ddf5f5d768f64ec116fde). Inspected the README, LICENSE and `skills/cnki-skills/payload/scripts/decide.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
