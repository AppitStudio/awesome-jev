# opencode2-jev-router by vkkotha (OpenCode 2 plugin that routes each `auto` prompt to a model tier chosen by Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An OpenCode 2 plugin that adds a virtual `Auto (Jev-1.14)` model to each routed provider: a `jev-*` decision model classifies every prompt as `fast`, `balanced`, `deep` or `frontier`, and the plugin swaps in that tier's real model for the request, falling back down the tier chain when a model is unavailable. An optional TUI footer shows the tier, confidence and destination. Published on npm.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vkkotha/opencode2-jev-router) |
| Maintainer | [vkkotha](https://github.com/vkkotha). Independently curated. |
| Format | OpenCode 2 plugin (TypeScript; server + TUI parts) |
| Requirements | OpenCode 2 (`@opencode/plugin` V2 API) with a provider that offers a `jev-*` model (it prefers `jev-1.14`). |
| License | [MIT](https://github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/index.ts`](https://github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/index.ts) at the pinned commit. |

## When to use

- OpenCode 2 users who want cheaper models for easy prompts without picking a model by hand.
- Mismatch: OpenCode V1, or setups without a provider that serves a `jev-*` model (routing is then disabled).

## How it works

`src/index.ts` looks up the configured or newest available `jev-*` model among OpenCode's providers, sends the prompt for tier classification, and below `minConfidence` (default 0.55) or under `minPromptLength` keeps the base model. Routes, base models and the classifier are overridable in plugin options. Integration evidence: [`src/index.ts`](https://github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/index.ts).

## Get started

Add the plugin, then set a routed provider's `auto` as the default model.

```sh
opencode plugin add opencode2-jev-router
# opencode.json: { "model": "opencode-go/auto" }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Router plugin: [github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/index.ts](https://github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/index.ts)
- TUI footer: [github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/tui.tsx](https://github.com/vkkotha/opencode2-jev-router/blob/0278721c155dfc69d260fbdb8ae3d31bacddf484/src/tui.tsx)
- npm package: [www.npmjs.com/package/opencode2-jev-router](https://www.npmjs.com/package/opencode2-jev-router)

## Limits and data handling

Prompts are sent to whichever provider serves the `jev-*` classifier. Tier choices are model judgements; check the destination model IDs exist on your plan (`opencode models`). Logs and a status file are written under `~/.local/share/opencode` unless turned off. Version 1.0.3 on npm; repository created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 0278721c155d](https://github.com/vkkotha/opencode2-jev-router/tree/0278721c155dfc69d260fbdb8ae3d31bacddf484). Inspected the README, LICENSE and `src/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
