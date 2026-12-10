# deKide by Jovian Lim (Rust CLI, library and MCP server that turns Jev or Gemini Decision answers into accept, reject or abstain verdicts)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A zero-dependency Rust library, `dekide` CLI, stdio MCP server and coding-agent hook binary for decision models. You send one input and typed questions (`noul`, `choice`, `score`, `box`); it returns calibrated probabilities plus a selective verdict (`accept`, `reject` or `abstain`) from declarative policy bundles with tuned thresholds. Ships starter policies (spec compliance, test value, workflow gate, visual oracle), a calibration harness (Brier, ECE, risk-coverage, conformal quantiles, perturbation flip rates) and opt-in shadow-mode hooks for agent routing, skill suggestion and diff-risk gating. Providers: TypeSafe `jev-latest`, Google `gemini-decision-1` or your own.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Kiriketsuki/deKide) |
| Maintainer | [Jovian Lim (Kiriketsuki)](https://github.com/Kiriketsuki). Independently curated. |
| Format | Rust CLI + library + MCP server (v0.2.0) |
| Requirements | Rust 1.88+ to build from the checkout; `TYPESAFE_API_KEY` (or a key file under `~/.config/dekide`) for Jev, or a Gemini key. |
| License | [MIT](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/typesafe.rs`](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/src/providers/typesafe.rs) at the pinned commit. |

## When to use

- Agent harnesses and CI gates that need a decision model's answer turned into an explicit accept/reject/abstain action with measured thresholds.
- Mismatch: free-form generation, or teams that cannot send inputs to a hosted provider (a custom local provider must be written).

## How it works

`src/providers/typesafe.rs` posts to `https://api.typesafe.ai/v1/systemone` with default model `jev-latest` (override with `DEKIDE_TYPESAFE_MODEL` / `DEKIDE_TYPESAFE_ENDPOINT`), supports Noul, Choice, Score and Box questions and inline PNG/JPEG, and `--long-context`; the policy engine then applies accept/reject/abstain cutoffs. Integration evidence: [`src/providers/typesafe.rs`](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/src/providers/typesafe.rs).

## Get started

Build from the checkout, check providers and keys, then run a starter policy or preset.

```sh
git clone https://github.com/Kiriketsuki/deKide && cd deKide
cargo install --locked --path .
export TYPESAFE_API_KEY=...
dekide doctor
dekide preset route-skill --input "Investigate why webhook retries stop after HTTP 429." --provider typesafe
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (policies, presets, providers): [github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/README.md](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/README.md)
- Calibration report: [github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/docs/calibration.md](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/docs/calibration.md)
- MCP setup: [github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/docs/mcp.md](https://github.com/Kiriketsuki/deKide/blob/2192724f85c7db7986a6d921f497b6e63407001d/docs/mcp.md)

## Limits and data handling

The published calibration numbers (42 labeled cases) were measured on Gemini Decision 1's free tier, not on Jev; retune thresholds for Jev before relying on them. Not published to crates.io; install from source. Inputs are sent to the selected provider. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 2192724f85c7](https://github.com/Kiriketsuki/deKide/tree/2192724f85c7db7986a6d921f497b6e63407001d). Inspected the README, LICENSE and `src/providers/typesafe.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
