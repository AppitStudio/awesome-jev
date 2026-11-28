# Distill Knowledge Work by TJ4519 (agent skill that turns a successful agent run into a reusable SKILL.md, with optional Jev source-to-claim triage)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Agent skill and Python runner: mark a successful agent run, recover its evidence, write a candidate `SKILL.md`, and compare fresh agents with and without it under abstention gates, keeping inputs, attempts and reviews tied to the tested version. An optional Jev step asks whether a source passage supports, narrows, contradicts or doesn't address a specific claim, to suggest where an analyst should look; the analyst still checks the original evidence.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/TJ4519/distill-knowledge-work) |
| Maintainer | [TJ4519](https://github.com/TJ4519). Independently curated. |
| Format | Agent skill (SKILL.md + Python scripts) |
| Requirements | An Agent Skills host (installed with `npx skills`), Python; a TypeSafe key only for the optional Jev step. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`distill-knowledge-work/scripts/jev.py`](https://github.com/TJ4519/distill-knowledge-work/blob/ab2463f2fbdd639b3bf48d11cd59196a846e9d95/distill-knowledge-work/scripts/jev.py) at the pinned commit. |

## When to use

- Analysts and agent builders who want to turn one good research or writing run into a tested reusable skill.
- Mismatch: users looking for a Jev-centred tool; Jev is an optional helper here.

## How it works

`distill-knowledge-work/scripts/jev.py` builds a bounded claim/source state (≤16,000 characters) with one `choice` question and, in live mode, posts it to `https://api.typesafe.ai/v1/systemone` (default `jev-1.14.0`); preview mode prints the request without sending it. Integration evidence: [`distill-knowledge-work/scripts/jev.py`](https://github.com/TJ4519/distill-knowledge-work/blob/ab2463f2fbdd639b3bf48d11cd59196a846e9d95/distill-knowledge-work/scripts/jev.py).

## Get started

Add the skill with the Agent Skills CLI and pick your host.

```sh
npx skills add TJ4519/distill-knowledge-work --skill distill-knowledge-work
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Worked example: [github.com/TJ4519/distill-knowledge-work/blob/main/examples/friday/README.md](https://github.com/TJ4519/distill-knowledge-work/blob/main/examples/friday/README.md)

## Limits and data handling

The Jev step sends the selected claim and excerpt to TypeSafe only when run live. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit ab2463f2fbdd](https://github.com/TJ4519/distill-knowledge-work/tree/ab2463f2fbdd639b3bf48d11cd59196a846e9d95). Inspected the README, `SKILL.md` and `scripts/jev.py` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
