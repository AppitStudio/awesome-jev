# dsh-subagent-routing by Purwanto (pinned deep and light subagent routes plus Jev decide and route_task tools for DeepSeek Harness)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

DeepSeek Harness bundle that adds a Routed agent preset, where hard work always goes to a pinned deep subagent and light work to a pinned cheap one, plus two tools: `decide`, a typed choice among 2–8 options answered by Jev with confidence and per-option probabilities, and `route_task`, where Jev picks light or deep and the tool spawns that subagent itself. The default preset is untouched until you select Routed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/po3nx/dsh-subagent-routing) |
| Maintainer | [Purwanto (po3nx)](https://github.com/po3nx). Independently curated. |
| Format | DeepSeek Harness plugin (JavaScript) |
| Requirements | DeepSeek Harness; an OpenCode Go API key (route 1) or a TypeSafe API key (route 2) for Jev. |
| License | [MIT](https://github.com/po3nx/dsh-subagent-routing/blob/cbd5f7c8c50e98ff471e0a69665255a206065b8c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev.js`](https://github.com/po3nx/dsh-subagent-routing/blob/cbd5f7c8c50e98ff471e0a69665255a206065b8c/lib/jev.js) at the pinned commit. |

## When to use

- DeepSeek Harness users who want explicit, cheap-vs-deep delegation and calibrated choices inside agent runs.
- Mismatch: other harnesses; it is DSH-specific.

## How it works

`lib/jev.js` sends `{ state, model, questions }` to each configured Jev provider in order, OpenCode Go first and then `https://api.typesafe.ai/v1/systemone`, skipping routes without a key. Integration evidence: [`lib/jev.js`](https://github.com/po3nx/dsh-subagent-routing/blob/cbd5f7c8c50e98ff471e0a69665255a206065b8c/lib/jev.js).

## Get started

Install it into a DSH profile from GitHub and select the Routed preset.

```sh
dsh plugin --profile web add github:po3nx/dsh-subagent-routing
export TYPESAFE_API_KEY=...   # or OPENCODE_GO_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Choosing your routes: [github.com/po3nx/dsh-subagent-routing#choosing-your-routes](https://github.com/po3nx/dsh-subagent-routing#choosing-your-routes)

## Limits and data handling

Decision state goes to OpenCode Go or TypeSafe depending on which key is set.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit cbd5f7c8c50e](https://github.com/po3nx/dsh-subagent-routing/tree/cbd5f7c8c50e98ff471e0a69665255a206065b8c). Inspected the README, LICENSE and `lib/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
