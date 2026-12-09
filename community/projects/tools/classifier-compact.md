# classifier-compact by Carlos Buratto (context compaction for the pi coding agent where a decision model such as Jev scores each turn and code keeps the best ones word for word)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A pi extension that replaces summary-style context compaction. Each user turn becomes a span, and a System One classifier answers two typed questions per span in one call: a 0–3 value score (how much would someone resuming the task need this verbatim?) and a role label kept for the audit trail. Code then spends a fixed budget, first taking the best span from each time window and then by score, and assembles the kept spans verbatim with pi's file lists. Nace's Drex is the default; Jev is selected with `PI_COMPACT_PROVIDER=typesafe`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cbxcvl/classifier-compact) |
| Maintainer | [Carlos Buratto](https://github.com/cbxcvl). Independently curated. |
| Format | pi extension (TypeScript, npm `classifier-compact`) |
| Requirements | The pi coding agent and either a Nace key (default) or a TypeSafe key with `PI_COMPACT_PROVIDER=typesafe` (`jev-latest`, built into pi). |
| License | [MIT](https://github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`extensions/classifier-compact.ts`](https://github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/extensions/classifier-compact.ts) at the pinned commit. |

## When to use

- Long pi sessions where exact strings (file paths, error messages, constraints) must survive compaction.
- Mismatch: agents other than pi, or users who want a prose summary.

## How it works

`extensions/classifier-compact.ts` builds the per-span Score and Choice questions and calls the configured System One provider through pi; with the `typesafe` provider the request goes to pi's built-in Jev model (`jev-latest`). `PI_COMPACT_DEBUG=1` prints the full ranking and budget arithmetic. Integration evidence: [`extensions/classifier-compact.ts`](https://github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/extensions/classifier-compact.ts).

## Get started

Install it with pi's package manager, then switch the provider to Jev.

```sh
pi install npm:classifier-compact
# or: pi install git:github.com/cbxcvl/classifier-compact@v0.1.0
export PI_COMPACT_PROVIDER=typesafe
export PI_COMPACT_MODEL=jev-latest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Calibration script: [github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/tests/calibration.mjs](https://github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/tests/calibration.mjs)
- Nace provider: [github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/extensions/nace-provider.ts](https://github.com/cbxcvl/classifier-compact/blob/a39b02acb9817e61df806d2b827a92ed6b1ae618/extensions/nace-provider.ts)
- pi coding agent: [github.com/earendil-works/pi-coding-agent](https://github.com/earendil-works/pi-coding-agent)

## Limits and data handling

Jev is optional; the default provider is Nace's Drex. The spans being compacted, which can include secrets from the session, are sent to the chosen provider. The kept text is verbatim, so anything sensitive in a kept span stays in context.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit a39b02acb981](https://github.com/cbxcvl/classifier-compact/tree/a39b02acb9817e61df806d2b827a92ed6b1ae618). Inspected the README, LICENSE and `extensions/classifier-compact.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
