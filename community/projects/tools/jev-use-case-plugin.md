# jev-use-case plugin by Yiming Yan (Claude Code skill that turns a repeated judgment into a Jev decision spec with questions, thresholds, cost and a test plan)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code plugin with one skill. Ask it to design a Jev use case and it works through eight steps: does the task fit Jev, the Choice, Score and Noul questions, one fan-out request, confidence routing, a monthly cost estimate and a calibration test plan. References include 16 worked use cases with question sets and costs, question-writing rules and Jev's known weak spots, and the API shapes; two small scripts estimate cost and compute accuracy by confidence band from labelled results. The README says the content is summarised from jevhub.io (independent of TypeSafe) as of November 2026.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/YimingYAN/jev-plugin) |
| Maintainer | [Yiming Yan](https://github.com/YimingYAN). Independently curated. |
| Format | Claude Code plugin (skill + Python helper scripts) |
| Requirements | Claude Code; a TypeSafe API key only if you run the generated requests. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/jev-use-case/skills/jev-use-case/SKILL.md`](https://github.com/YimingYAN/jev-plugin/blob/97a218d5ccb6811e6103bc4697918790cf5aaa47/plugins/jev-use-case/skills/jev-use-case/SKILL.md) at the pinned commit. |

## When to use

- Developers deciding whether a classify, route, triage or gate step should move to Jev.
- Mismatch: official guidance; it is a third-party summary, so check TypeSafe's docs before shipping.

## How it works

`SKILL.md` is the eight-step workflow and output template; `scripts/estimate_cost.py` and `scripts/calibrate.py` handle cost and threshold maths, and `references/api.md` documents `/v1/systemone` requests. Integration evidence: [`plugins/jev-use-case/skills/jev-use-case/SKILL.md`](https://github.com/YimingYAN/jev-plugin/blob/97a218d5ccb6811e6103bc4697918790cf5aaa47/plugins/jev-use-case/skills/jev-use-case/SKILL.md).

## Get started

Add the marketplace, install the plugin, then ask Claude to design a Jev use case.

```sh
claude plugin marketplace add YimingYAN/jev-plugin
claude plugin install jev-use-case@jev-tools
# then: /jev-use-case:jev-use-case
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Use-case catalog: [github.com/YimingYAN/jev-plugin/blob/main/plugins/jev-use-case/skills/jev-use-case/references/use-case-catalog.md](https://github.com/YimingYAN/jev-plugin/blob/main/plugins/jev-use-case/skills/jev-use-case/references/use-case-catalog.md)

## Limits and data handling

The skill itself makes no Jev calls; generated specs are only as current as the November 2026 summary. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 97a218d5ccb6](https://github.com/YimingYAN/jev-plugin/tree/97a218d5ccb6811e6103bc4697918790cf5aaa47). Inspected the README, licence status (no licence file) and `plugins/jev-use-case/skills/jev-use-case/SKILL.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
