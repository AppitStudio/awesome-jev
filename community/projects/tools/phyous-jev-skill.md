# jev-skill by Philip Youssef (a fast filter, rank, classify and pick tool that coding agents call on their own judgment)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A `jev` CLI plus skill, hooks and plugins for Claude Code and Codex. The agent hands Jev a list of files, results or options and gets back a filtered, ranked, classified or picked shortlist, so it reads less before deciding; a command guard adapted from OpenRouter's Jev auto-approve cookbook is included. Jev narrows, the agent decides.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/phyous/jev-skill) |
| Maintainer | [Philip Youssef (phyous)](https://github.com/phyous). Independently curated. |
| Format | Python CLI + agent skill, hooks and plugins |
| Requirements | Python with uv; a TypeSafe API key (or OpenRouter, Vercel, Cloudflare, Opper or LiteLLM as provider). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/providers.py`](https://github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/src/jev/providers.py) at the pinned commit. |

## When to use

- Coding-agent users who want cheap structured narrowing (which files, which results, which option) before the agent spends tokens reading.
- Mismatch: a permission system; the README says live agreement and A/B evals are still pending.

## How it works

`src/jev/providers.py` sends typed questions to Jev (`jev-latest` by default) through TypeSafe direct or the other configured providers; `src/jev/commands.py` maps the filter, rank, pick and classify commands onto those calls. Integration evidence: [`src/jev/providers.py`](https://github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/src/jev/providers.py).

## Get started

The README asks you to point your agent at the repo and say "install this"; INSTALL.md installs the CLI with uv from a tag.

```sh
uv tool install --force "git+https://github.com/phyous/jev-skill"
jev --version
jev doctor   # checks keys and providers
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Spec: [github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/docs/spec.md](https://github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/docs/spec.md)
- Provisional evals: [github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/docs/evals.md](https://github.com/phyous/jev-skill/blob/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5/docs/evals.md)

## Limits and data handling

The items and question go to the chosen provider. Status is v0.2.0, tested on synthetic fixtures; the eval numbers are provisional. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 693bb715464d](https://github.com/phyous/jev-skill/tree/693bb715464df6a87ec4a4f7548b6f4cacfa1cf5). Inspected the README, licence status (no licence file) and `src/jev/providers.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
