# Internal Link Jev by redactedCHAD (a Codex and Claude Code skill that audits a website's internal links, with Jev judging each suggested link through Treg and a reviewable dashboard)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

An agent skill for SEO internal-link audits. It crawls a site, picks candidate anchors locally, and has Jev judge whether each suggested link between two pages fits, using Choice and Noul questions. Results land in an HTML dashboard with a review queue, approval buttons and exports; approvals never edit the live site. Jev is called through the Treg CLI, so no OpenRouter or TypeSafe key is needed, and a spending cap is checked against your Treg balance before a run. Two worked examples on a local home-services site show 61 and 29 suggestions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/redactedCHAD/internal-link-jev) |
| Maintainer | [redactedCHAD](https://github.com/redactedCHAD). Independently curated. |
| Format | Agent skill (Python scripts) for Codex and Claude Code, with HTML dashboards |
| Requirements | Python, the Treg CLI signed in with a funded balance (Jev calls are paid through Treg), and Codex or Claude Code to run the skill. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/jev-internal-links/scripts/score.py`](https://github.com/redactedCHAD/internal-link-jev/blob/007026f7e364373949a65c6d65d6fa3b7154dee7/skills/jev-internal-links/scripts/score.py) at the pinned commit. |

## When to use

- SEO consultants and site owners who want internal-link suggestions with a review step before anything changes.
- Mismatch: automatic link insertion; the dashboard only records approvals.

## How it works

`skills/jev-internal-links/scripts/score.py` writes each batch of link candidates as a request and runs `treg call openrouter.ai-judge.decide` with model `typesafe/jev-1.13`; `run.py` checks the Treg balance and reserves up to $0.0005 per call against your cap, and the answers drive the shortlist and dashboard. Integration evidence: [`skills/jev-internal-links/scripts/score.py`](https://github.com/redactedCHAD/internal-link-jev/blob/007026f7e364373949a65c6d65d6fa3b7154dee7/skills/jev-internal-links/scripts/score.py).

## Get started

Copy the skill into your agent's skills folder, sign in to Treg, then ask the agent to audit a site.

```sh
git clone https://github.com/redactedCHAD/internal-link-jev.git
cp -r internal-link-jev/skills/jev-internal-links ~/.claude/skills/   # or ~/.codex/skills/
treg login && treg --json balance
# open examples/ace-north-metro-denver/out/jev-dashboard.html to see a finished audit
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- V2 run notes: [github.com/redactedCHAD/internal-link-jev/blob/007026f7e364373949a65c6d65d6fa3b7154dee7/examples/ace-north-metro-denver-v2/FIT-RUN.md](https://github.com/redactedCHAD/internal-link-jev/blob/007026f7e364373949a65c6d65d6fa3b7154dee7/examples/ace-north-metro-denver-v2/FIT-RUN.md)
- Treg listing: [jevlist.ai/projects/treg](https://jevlist.ai/projects/treg)

## Limits and data handling

Page text and link candidates go to Treg, which relays them to Jev. Calls are billed to your Treg balance. The example site's branding and content belong to its owners. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 007026f7e364](https://github.com/redactedCHAD/internal-link-jev/tree/007026f7e364373949a65c6d65d6fa3b7154dee7). Inspected the README, the repository root (no licence file) and `skills/jev-internal-links/scripts/score.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
