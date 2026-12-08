# kotone-plugin-jev by l1veIn (a Jev decision-engine plugin for the Kotone desktop companion; Chinese docs)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A plugin, following Kotone plugin standard 0.2, that gives Kotone companions and automations calibrated Jev decisions. It ships as one Rust executable and exposes four MCP tools: `jev.choose`, `jev.yes_no`, `jev.score` and `jev.status` (configuration, metrics and the last 50 decisions), plus `jev.decided` / `jev.failed` events and shared state. Two optional Luau automations (off by default) use `jev.choose` to decide whether to nudge the companion when idle or when a game starts or stops, with cooldowns and do-not-disturb rules, and an in-app console lets you test decisions. It also works with OpenRouter Decisions and custom gateways.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/l1veIn/kotone-plugin-jev) |
| Maintainer | [l1veIn](https://github.com/l1veIn). Independently curated. |
| Format | Kotone plugin (Rust executable + MCP tools + Luau automations) |
| Requirements | Kotone (by the same maintainer) and a TypeSafe API key; `JEV_BASE_URL` and `JEV_MODEL` are configurable. |
| License | [MIT](https://github.com/l1veIn/kotone-plugin-jev/blob/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/state.rs`](https://github.com/l1veIn/kotone-plugin-jev/blob/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/src/state.rs) at the pinned commit. |

## When to use

- Kotone users who want companions and automations to make calibrated choose / yes-no / score decisions.
- Mismatch: anyone not using Kotone; docs are in Chinese.

## How it works

`src/state.rs` defaults to `https://api.typesafe.ai` with model `jev-latest`; `src/client.rs` resolves `/v1/systemone` (or OpenRouter's `/api/alpha/decisions`) and `src/tools.rs` maps the four MCP tools to Jev questions. Integration evidence: [`src/state.rs`](https://github.com/l1veIn/kotone-plugin-jev/blob/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/src/state.rs).

## Get started

Install it from Kotone's plugin market or straight from the GitHub repository, then set your key in the plugin settings.

```sh
kotone-cli plugin install market:jev
# or
kotone-cli plugin install https://github.com/l1veIn/kotone-plugin-jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Automations: [github.com/l1veIn/kotone-plugin-jev/tree/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/automations](https://github.com/l1veIn/kotone-plugin-jev/tree/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/automations)
- Plugin manifest: [github.com/l1veIn/kotone-plugin-jev/blob/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/plugin.toml](https://github.com/l1veIn/kotone-plugin-jev/blob/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d/plugin.toml)
- Kotone: [github.com/l1veIn/kotone](https://github.com/l1veIn/kotone)

## Limits and data handling

Context passed to the tools goes to TypeSafe (or the configured gateway). Automations are off by default.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit c34ad2c4e083](https://github.com/l1veIn/kotone-plugin-jev/tree/c34ad2c4e083174cdcbd4f29a1ccd8b745aac39d). Inspected the README, LICENSE and `src/state.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
