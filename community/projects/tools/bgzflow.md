# BGZFLOW by Simeon Kontogeorges (multi-provider coding-agent plugin with an optional Jev decision layer for skill selection and review gates)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Large plugin for Claude Code, Codex, Grok and Antigravity that splits planning, work-order dispatch, cross-family review and live-surface verification across several frontier and local models. Its optional System One layer sends small routing questions (which skill applies, is this diff high-risk, did this screenshot clip a button) to Jev 1.14 instead of a frontier model, adapting TypeSafe's skill-suggestion cookbook, while deterministic tables in code turn the probabilities into actions. Also includes a local LoRA consolidation loop. The README is ambitious; treat its claims as the maintainer's own.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/socialiserapp-design/BGZFLOW) |
| Maintainer | [Simeon Kontogeorges (socialiserapp-design)](https://github.com/socialiserapp-design). Independently curated. |
| Format | Agent host plugin (Node.js build) |
| Requirements | Node.js 22+; a supported agent host (Claude Code, Codex, Grok or Antigravity); optional TypeSafe key (`TYPESAFE_API_KEY` or a protected key file) for the Jev layer. |
| License | [MIT](https://github.com/socialiserapp-design/BGZFLOW/blob/adcc3b9a14b7e84f2d4f8ed0b044aedc8451a390/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`tools/foundation/jev-provider.mjs`](https://github.com/socialiserapp-design/BGZFLOW/blob/adcc3b9a14b7e84f2d4f8ed0b044aedc8451a390/tools/foundation/jev-provider.mjs) at the pinned commit. |

## When to use

- Developers already running several coding agents who want cheap typed routing decisions between them.
- Mismatch: a small, single-agent setup; this is a big framework with many moving parts.

## How it works

`tools/foundation/jev-provider.mjs` imports `noul` and `choice` from `@typesafe-ai/sdk` and asks Jev to pick among skills and methods from sanitised selection context; without a key the layer stays in preview mode and makes no network calls. Integration evidence: [`tools/foundation/jev-provider.mjs`](https://github.com/socialiserapp-design/BGZFLOW/blob/adcc3b9a14b7e84f2d4f8ed0b044aedc8451a390/tools/foundation/jev-provider.mjs).

## Get started

Build the plugin and load it through your agent host's plugin interface.

```sh
git clone https://github.com/socialiserapp-design/BGZFLOW && cd BGZFLOW
npm ci
node scripts/build-foundation.mjs
claude --plugin-dir dist/bgzflow   # optional: export TYPESAFE_API_KEY=... for the Jev layer
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How to use: [github.com/socialiserapp-design/BGZFLOW/blob/main/HOW-TO-USE.md](https://github.com/socialiserapp-design/BGZFLOW/blob/main/HOW-TO-USE.md)

## Limits and data handling

With the Jev layer on, sanitised selection context and method descriptions go to TypeSafe. Other providers receive whatever their agents send. Bundled third-party licences are listed in `LICENSES/` and `THIRD_PARTY_NOTICES.md`.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit adcc3b9a14b7](https://github.com/socialiserapp-design/BGZFLOW/tree/adcc3b9a14b7e84f2d4f8ed0b044aedc8451a390). Inspected the README, LICENSE and `tools/foundation/jev-provider.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
