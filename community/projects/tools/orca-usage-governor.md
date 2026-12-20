# Orca Usage Governor

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Orca plugin that routes coding work across Claude, Codex, Antigravity and Cursor subscriptions by quota, using optional Jev classification of sanitized task summaries.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mculp/orca-usage-governor) |
| Maintainer | [mculp](https://github.com/mculp). Independently curated. |
| Format | Orca plugin, CLI and MCP server (Node.js, MIT) |
| Requirements | Orca 1.4.276+, Node.js 20+; optional Jev key via Orca secrets or `OPENROUTER_API_KEY`. |
| License | [MIT](https://github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/core/jev.mjs`](https://github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/src/core/jev.mjs) at the pinned commit. |

## When to use

- You juggle several coding-agent subscriptions and want quota-aware routing with decision logs and savings reports.
- You want optional Jev classification with a safe local-rules fallback.

## How it works

With Jev enabled, a sanitized summary (up to 480 characters) goes to OpenRouter `/api/alpha/decisions` using `typesafe/jev-1.14`; low confidence, offline or unsafe responses fall back to local rules (`src/core/jev.mjs`). Integration evidence: [`src/core/jev.mjs`](https://github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/src/core/jev.mjs).

## Get started

Install with the Orca CLI; supply a key in Policy or `OPENROUTER_API_KEY` for the standalone CLI.

```sh
orca plugin install mculp/orca-usage-governor --json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/src/core/jev.mjs](https://github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/src/core/jev.mjs)
- Project README: [github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/README.md](https://github.com/mculp/orca-usage-governor/blob/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343/README.md)

## Limits and data handling

Jev is optional and can be disabled (`policy.jevEnabled=false`). Classification can incur charges via OpenRouter; summaries must be kept non-sensitive. Needs Orca 1.4.276+ and Node 20+.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit ab87a3211e8e](https://github.com/mculp/orca-usage-governor/tree/ab87a3211e8e1a9eb57a9ecef35c4d133f17a343). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
