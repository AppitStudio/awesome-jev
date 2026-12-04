# pi-jev-auto-model by Yiwen Lu (a Pi extension where Jev picks the model and thinking level for each new session)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Add placeholder models such as `jev-auto/auto-jev-main` to Pi's model catalog and start sessions on them; on the first prompt the extension asks Jev which real model fits, using a profile that describes when to use each one, then asks a second question for the thinking level, and switches the session before the first request.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yiwenlu66/pi-jev-auto-model) |
| Maintainer | [Yiwen Lu (yiwenlu66)](https://github.com/yiwenlu66). Independently curated. |
| Format | TypeScript Pi extension |
| Requirements | The Pi coding agent and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`extensions/index.ts`](https://github.com/yiwenlu66/pi-jev-auto-model/blob/e23fba791e8e8f7d335a610d6caa1f2f64b32f2f/extensions/index.ts) at the pinned commit. |

## When to use

- Pi users with several models who want each session started on the cheapest one that fits.
- Mismatch: per-turn routing; it decides once per session.

## How it works

`extensions/index.ts` posts the first prompt as `state` to `https://api.typesafe.ai/v1/systemone` (`jev-latest` by default) with two Choice questions, model and thinking level, built from your profile. Integration evidence: [`extensions/index.ts`](https://github.com/yiwenlu66/pi-jev-auto-model/blob/e23fba791e8e8f7d335a610d6caa1f2f64b32f2f/extensions/index.ts).

## Get started

Clone into Pi's agent folder and symlink the extension, then add placeholder models and a profile.

```sh
git clone https://github.com/yiwenlu66/pi-jev-auto-model ~/.pi/agent/git/github.com/yiwenlu66/pi-jev-auto-model
mkdir -p ~/.pi/agent/extensions/jev-auto-model
ln -s ~/.pi/agent/git/github.com/yiwenlu66/pi-jev-auto-model/extensions/index.ts ~/.pi/agent/extensions/jev-auto-model/index.ts
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example profiles: [github.com/yiwenlu66/pi-jev-auto-model/tree/e23fba791e8e8f7d335a610d6caa1f2f64b32f2f/examples](https://github.com/yiwenlu66/pi-jev-auto-model/tree/e23fba791e8e8f7d335a610d6caa1f2f64b32f2f/examples)

## Limits and data handling

The first prompt of each session goes to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit e23fba791e8e](https://github.com/yiwenlu66/pi-jev-auto-model/tree/e23fba791e8e8f7d335a610d6caa1f2f64b32f2f). Inspected the README, licence status (no licence file) and `extensions/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
