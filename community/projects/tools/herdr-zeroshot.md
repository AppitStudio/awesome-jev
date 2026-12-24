# ZeroShot (herdr-zeroshot)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Overlay mod for the Herdr coding-agent launcher that translates and routes prompts to an installed agent CLI, model and effort level, with an optional TypeSafe Jev Turbo Mode for routing and prompt QA.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zeroshotordie/herdr-zeroshot) |
| Maintainer | [zeroshotordie](https://github.com/zeroshotordie). Independently curated. |
| Format | Herdr app mod (JavaScript, no third-party dependencies; MIT) |
| Requirements | Herdr (`herdr-app`) with its mod support; optional `TYPESAFE_API_KEY` or `JEV_TYPESAFE_API_KEY` for Jev Turbo Mode. |
| License | [MIT](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`mods/zeroshot/jev-core.js`](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/mods/zeroshot/jev-core.js) at the pinned commit. |

## When to use

- You launch several coding-agent CLIs from Herdr and want prompts cleaned up and routed to a suitable agent, model and effort.
- You want optional Jev-based routing and adversarial prompt QA on top of the local router.

## How it works

By default ZeroShot uses a local router with no keys: it can translate a rough prompt into a brief with an installed flagship CLI, then picks harness, model, effort and execution mode. When a TypeSafe key is present and Jev is enabled, Tier 2 sends the scrubbed draft prompt and workspace context to `https://api.typesafe.ai/v1/systemone` (`jev-1.16.0`) for routing signals and optional Jev QA. Integration evidence: [`mods/zeroshot/jev-core.js`](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/mods/zeroshot/jev-core.js).

## Get started

The README's standard install asks your Herdr agent to add the mod:

```text
Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/zeroshotordie/herdr-zeroshot
```

Manual install copies `mods/zeroshot/` into `~/.config/herdr-app/mods/zeroshot/` and merges `keys.json`. Jev Turbo Mode is optional and sends scrubbed prompt text to TypeSafe, which may incur charges. Not installed on the review host.

## Examples and demos

- Jev client: [github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/mods/zeroshot/jev-core.js](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/mods/zeroshot/jev-core.js)
- Recipe: [github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/RECIPE.md](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/RECIPE.md)
- Project README: [github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/README.md](https://github.com/zeroshotordie/herdr-zeroshot/blob/e368cce8400e08e3d98050ad698dd01b7ccd1cf3/README.md)

## Limits and data handling

Jev use is optional and off without a TypeSafe key. The README says secret-like tokens are redacted and home paths collapsed before Tier 2 calls, but review what prompt text you are comfortable sending. Independent community mod, not affiliated with Herdr or TypeSafe.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit e368cce8400e](https://github.com/zeroshotordie/herdr-zeroshot/tree/e368cce8400e08e3d98050ad698dd01b7ccd1cf3). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
