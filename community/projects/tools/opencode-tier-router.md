# opencode-tier-router by Brice Sauvajon (OpenCode plugin that picks a model and variant cost tier for each request on Jev's advice)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

OpenCode V2 plugin for `auto` sessions: before each request it asks Jev (the `opencode-go/jev-1.14` decision model that comes with the OpenCode Go plan) to classify the task, then picks a model and variant from a configurable cost ladder inside the same provider through OpenCode's native model-resolve hook. Budget, cache and capacity guards apply, and a local heuristic takes over when Jev is slow, unavailable or out of credit, so the classifier never blocks a request.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bsauvajon/opencode-tier-router) |
| Maintainer | [Brice Sauvajon](https://github.com/bsauvajon). Independently curated. |
| Format | OpenCode plugin (TypeScript, Bun) |
| Requirements | OpenCode V2 with the OpenCode Go plan (Jev included there); Bun for development. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/bsauvajon/opencode-tier-router/blob/3ed936d99f3738df16131311cb804ce105101626/src/jev.ts) at the pinned commit. |

## When to use

- OpenCode Go users who want cheap tasks on cheap tiers automatically.
- Mismatch: cross-provider routing; OpenCode keeps requests within one provider.

## How it works

`src/jev.ts` asks Jev four routing questions through OpenCode's `experimental.generate.decisions` (model `opencode-go/jev-1.14`, fallback `jev-1.13`) with a short time budget; `src/router.ts` maps the answer to a tier or falls back to the heuristic. Integration evidence: [`src/jev.ts`](https://github.com/bsauvajon/opencode-tier-router/blob/3ed936d99f3738df16131311cb804ce105101626/src/jev.ts).

## Get started

Link the plugin into your OpenCode config and enable it for your provider.

```sh
git clone https://github.com/bsauvajon/opencode-tier-router && cd opencode-tier-router
ln -s "$PWD" ~/.config/opencode/plugins/tier-router
# add {"package": "./plugins/tier-router", "options": {"providers": ["opencode-go"]}} to opencode.json plugins
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- French README: [github.com/bsauvajon/opencode-tier-router/blob/main/README.fr.md](https://github.com/bsauvajon/opencode-tier-router/blob/main/README.fr.md)

## Limits and data handling

Task summaries go to OpenCode's Jev route. Do not target the paid `opencode/jev-1.14` Zen route without credits (the README notes it returns 402). No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 3ed936d99f37](https://github.com/bsauvajon/opencode-tier-router/tree/3ed936d99f3738df16131311cb804ce105101626). Inspected the README, licence status (no licence file) and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
